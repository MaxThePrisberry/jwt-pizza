# Incident: 2026-12-02 20-35-43

All times are UTC. Local time (MST) is 7 hours behind.

## Summary

Between 20:35 and 21:41 on December 2, 2026, every pizza order on JWT Pizza failed. The pizza factory, the vendor that makes and signs each pizza, started rejecting every order with the message "chaos monkey" at 20:35:43. The failure was injected on the vendor side as a chaos test. Nothing in JWT Pizza's code or configuration changed.

Alerting caught it in under a minute and paged me at 20:37. I acknowledged the page at 20:42, but nobody worked the incident until 21:39. Once someone looked, the fix took two minutes. The factory's error response carried a support link, and following it ended the chaos at about 21:41.

This was a high severity incident. Ordering, the one feature that makes money, was down for 65 minutes and 100% of order attempts failed. Login, the menu and the franchise pages kept working. All 110 failed orders came from the traffic simulator and the synthetic check, so no real customers were affected and no support tickets were raised.

## Detection

Detection worked because the alerts watch what a customer would feel, from more than one angle. Four of the six rules fired:

| Rule | Fired | What it saw |
| --- | --- | --- |
| Chaos link | 20:36:30 | An order response carrying the factory's `followLinkToEndChaos` link |
| Error logs | 20:37:30 | More than 2 error log lines in 5 minutes. The normal rate is zero. |
| Pizza failures | 20:38:30 | More than 20% of orders failing over 5 minutes. It hit 100%. |
| Synthetic order | 20:38:30 | The synthetic diner failing 2 of its last 3 runs |

Pizza latency never fired, and that's the point of having several rules. The factory failed fast, in about 40 ms, so average latency looked healthy the whole time. A setup that only watched latency would have missed this outage completely.

The fastest rule was also the most specific. Chaos link is a tripwire for this exact failure, and without it Error logs would have paged one minute later. The general symptom rules were enough on their own.

All four alerts reached Grafana IRM as one alert group (#6), so one incident meant one page. IRM texted me at 20:37:03 and escalated to a phone call at 20:42:08. Detection took 47 seconds from the first failed order to the first firing alert. That isn't the part worth cutting in half. The response is.

## Impact

For 65 minutes, from 20:35:43 to 21:41:15, every attempt to buy a pizza failed with HTTP 500 and the message "Failed to fulfill order at factory". The service rolled back each failed order, so no diner was charged for a pizza they didn't get.

- 110 orders failed and none succeeded.
- Every other endpoint kept working. Traffic held steady at about 0.5 requests per second.
- The only diner affected was `d@jwt.com`, the account used by both the traffic simulator and the synthetic check. No real customers were affected and no support tickets were raised.

## Timeline

- _20:34:52_ - Last successful order.
- _20:35:43_ - The factory starts rejecting every order with "chaos monkey". First failed order.
- _20:36:30_ - Chaos link alert fires. Error logs and Pizza failures go pending.
- _20:37:02_ - IRM opens alert group #6 on the JWT Pizza escalation chain.
- _20:37:03_ - IRM texts the on-call engineer.
- _20:37:30_ - Error logs alert fires.
- _20:38:30_ - Pizza failures and Synthetic order alerts fire.
- _20:42:08_ - IRM escalates to a phone call.
- _20:42:21_ - Alert group acknowledged on the call. Escalation stops.
- _21:39_ - On-call engineer starts investigating.
- _21:40_ - The factory's report link is found in a failed synthetic run and opened.
- _21:40:24_ - Last failed order.
- _21:41:15_ - First successful order. Impact ends.
- _21:44:30_ - Synthetic order alert returns to normal.
- _21:45:30_ - Error logs, Pizza failures and Chaos link alerts return to normal.

## Response

Acknowledging a page is a promise that someone is working the incident. That promise wasn't kept here, and nothing in the system could tell.

I was the only responder. I pressed 1 on IRM's call at 20:42:21 to acknowledge the page, but I wasn't available to work it until 21:39. Acknowledging stopped the escalation chain, so nothing paged me again for 57 minutes, and there was no second person to escalate to. That gap is 57 of the incident's 65 minutes.

Once I started, it took two minutes. I opened the failed runs of the synthetic check. The check logs the full response body when an order fails, and that body held the factory's message "chaos monkey" and its report link. That made the cause clear right away. The failure was in the factory, not in JWT Pizza, so there was nothing to restart, roll back or redeploy.

## Root cause

The pizza factory rejected every order as part of a vendor-side chaos test. JWT Pizza calls the factory synchronously to complete every order and has no fallback, so any factory outage is a complete ordering outage.

## Resolution

I opened the factory's support link (`/api/support/<id>/report/<report id>`) from the failed order's response. That ended the chaos at the vendor, and the next order at 21:41:15 succeeded. I confirmed recovery from the synthetic check passing at 21:42 and from every alert returning to normal by 21:45:30. No code or deploy change was needed. For a real vendor outage, this step is the ticket you file with the vendor's support team.

The link was in the very first failed order at 20:35:43. If someone had worked the page when it arrived at 20:37, the outage would have lasted about 5 minutes instead of 65. Time to mitigate was bound entirely by the response.

## Prevention

No earlier incident had this root cause. The fire drills on December 1 produced the same symptom on purpose, with 22-pizza orders the factory rejects. That's why the alerts and the page were ready for it.

## Changes made

The alerts fired, so no rule changes were needed after the incident. These changes were made while preparing on December 1, each because a test showed a problem:

1. Every metric now carries the reporting task's hostname as an `instance` label. During a deploy, the old and new ECS tasks had written the same counters, and Grafana read that as 600 requests per second when real traffic was under 1. Rate-based alerts would have paged on every deploy.
1. Alerts now route through one notification policy that groups by service. The first fire drill paged three times for one incident, one alert group per rule. This incident became a single alert group holding all four alerts.
1. A Grafana synthetic check now logs in, orders a pizza and verifies the pizza's JWT with the factory every 2 minutes. When a step fails, it logs the response body. That's where the fix was found.
1. An admin-only chaos endpoint (`PUT /api/order/chaos/:state`) fails half of all orders at the factory call. It drives the same metrics, logs and rollback as a real factory failure, so the alerts can be tested on demand.

## Action items

1. Stop returning the factory's report link to diners. The service passes it to every customer as `followLinkToEndChaos`, so anyone placing an order could see the vendor's support link, or end the vendor's chaos themselves. Log it for the on-call engineer instead.
1. When the factory is down, tell diners that ordering is temporarily unavailable with a 503, instead of a generic 500. Every other part of the site keeps working, and the message should say so.
