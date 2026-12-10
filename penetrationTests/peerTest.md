# JWT Pizza Penetration Test Report

**Peers:** Maxwell Prisbrey (pizza.prisberry.click) and Yuto Kikuchi (pizza.deck-network.com)

**Dates of testing:** December 6-8, 2026

Each attack targets the production deployment over its public API. All testing was non-destructive: no data was deleted, and every write used throwaway test accounts.

---

## Self attacks

### Maxwell Prisbrey against pizza-service.prisberry.click

#### 1. Seeded accounts with published passwords

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A07 Identification and authentication failures |
| Severity | 2 |
| Description | The demo diner `d@jwt.com` / `diner` and franchisee `f@jwt.com` / `franchisee` both log in with passwords that are published in the course material. The franchisee account controls the pizzaPocket franchise and its stores. The seed admin was not reachable this way, because its password had already been rotated. |
| Images | Login returned 200 with a valid token for both accounts. |
| Corrections | The admin password was rotated before deployment. The diner and franchisee accounts were kept as demo logins and accepted as a known risk, since they hold no real customer data. |

#### 2. Internal error message disclosed to the client

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A05 Security misconfiguration |
| Severity | 1 |
| Description | `GET /api/order?page=abc` returned HTTP 500 with the body `{"message":"Undeclared variable: NaN"}`. The page value became `NaN` in the offset math, and the raw database driver error was passed straight back to the client. It wasn't injectable, because the value only reached arithmetic, but it leaked how the query is built. |
| Images | Response body `{"message":"Undeclared variable: NaN"}` with status 500. |
| Corrections | Unexpected errors now answer `{"message":"internal server error"}`, with the full detail kept in the exception log. The order page is validated and a non-integer returns 400. |

#### 3. One email could register more than one account

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A04 Insecure design |
| Severity | 1 |
| Description | Registering a second account with an email that was already in use returned 200 and a working token. Only the first account could log in afterward, so the second account was a dead row that still received a valid session at creation. |
| Images | Second registration returned 200 with a token for an email already on file. |
| Corrections | The user table now has a unique index on email. New databases get it from the schema, and existing databases get it at startup. A duplicate on register or update returns 409. |

#### 4. Vendor support link returned to customers

| Item | Result |
| --- | --- |
| Date | December 2, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A01 Broken access control |
| Severity | 1 |
| Description | Every order response passed the pizza factory's support link back to the diner as `followLinkToEndChaos`. During a vendor chaos event, any customer could read that link, or use it to end the vendor's chaos themselves. This was observed in production during a chaos incident on December 2. |
| Images | Order response contained `followLinkToEndChaos` with a factory support URL. |
| Corrections | The link is no longer returned to the client. The factory log still records the full response, so on-call keeps access to it. |

#### 5. Forged administrator token (defended)

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A07 Identification and authentication failures |
| Severity | 0 |
| Description | A diner's JWT was decoded, its roles were rewritten to admin, and it was re-signed with a guessed secret. The same payload was also sent with `alg: none`. Both were rejected with 401. The service only honors tokens it has stored in its auth table, so a forged token never matches. |
| Images | Both forged tokens returned `{"message":"unauthorized"}` with status 401. |
| Corrections | None needed. |

### Yuto Kikuchi against pizza-service.deck-network.com

Yuto's self-attack records were not received before the submission deadline.

---

## Peer attacks

### Maxwell Prisbrey against pizza-service.deck-network.com

#### 1. Client-controlled pricing

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.deck-network.com |
| Classification | A04 Insecure design |
| Severity | 2 |
| Description | The order endpoint trusts the price sent by the client. An order placed with a price of 0, and a second order placed with a price of -999, were both accepted and stored. Reading the orders back through `GET /api/order` confirmed the tampered prices persisted. A diner can order pizzas for free and can drive a store's recorded revenue negative. |
| Images | `GET /api/order` returned the stored items with `price: 0` and `price: -999`. |
| Corrections | Recommended: set each item's price from the menu on the server and reject any item whose price doesn't match, the way pizza.prisberry.click does. |

#### 2. Seeded accounts with published passwords

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.deck-network.com |
| Classification | A07 Identification and authentication failures |
| Severity | 2 |
| Description | The demo diner `d@jwt.com` / `diner` and franchisee `f@jwt.com` / `franchisee` both log in with published passwords. The franchisee account controls the pizzaPocket franchise, whose store showed real recorded revenue. |
| Images | Login returned 200 and a valid token for both accounts. |
| Corrections | Recommended: rotate these passwords, or remove the accounts if they aren't needed. |

#### 3. Production configuration disclosed by the docs endpoint

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.deck-network.com |
| Classification | A05 Security misconfiguration |
| Severity | 1 |
| Description | The public, unauthenticated `GET /api/docs` returns a config block that includes the pizza factory URL. It does not expose the database host. |
| Images | `GET /api/docs` response contained a `config` object with the factory URL. |
| Corrections | Recommended: remove the config block from the docs response. |

#### 4. Internal error message disclosed to the client

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.deck-network.com |
| Classification | A05 Security misconfiguration |
| Severity | 1 |
| Description | `GET /api/order?page=abc` returned HTTP 500 with `{"message":"Undeclared variable: NaN"}`, leaking the raw database driver error. |
| Images | Response body `{"message":"Undeclared variable: NaN"}` with status 500. |
| Corrections | Recommended: return a generic message for unexpected errors and validate the page parameter. |

#### 5. One email could register more than one account

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | pizza-service.deck-network.com |
| Classification | A04 Insecure design |
| Severity | 1 |
| Description | Registering a second account with an email already on file returned 200 and a token, the same design gap present on pizza.prisberry.click before it was fixed. |
| Images | Second registration on an existing email returned 200 with a token. |
| Corrections | Recommended: add a unique constraint on email and return 409 on a duplicate. |

### Yuto Kikuchi against pizza-service.prisberry.click

#### 1. Login brute force with no rate limiting

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A07 Identification and authentication failures |
| Severity | 2 |
| Description | Five rapid wrong-password logins were all answered immediately, with no throttling or lockout, so automated password guessing was feasible. |
| Images | Repeated failed logins each returned without delay. |
| Corrections | Failed logins are now rate limited per client, to 5 per account and 50 across all accounts in a 15 minute window. The counters ignore successful logins, and the limit throttles rather than locking an account, so one user can't lock another out. |

#### 2. CORS reflected any origin with credentials

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A05 Security misconfiguration |
| Severity | 2 |
| Description | A request with `Origin: https://evil.example.com` was answered with `Access-Control-Allow-Origin: https://evil.example.com` and `Access-Control-Allow-Credentials: true`, so a malicious site could make credentialed cross-origin calls as a logged-in victim. |
| Images | Response echoed the attacker's origin with credentials allowed. |
| Corrections | CORS now allows only the deployed frontend's origin, with `Vary: Origin`. Any other origin receives no CORS headers. |

#### 3. Production configuration disclosed by the docs endpoint

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A05 Security misconfiguration |
| Severity | 1 |
| Description | The public `GET /api/docs` returned a config block with the production RDS database host and the factory URL. |
| Images | `GET /api/docs` response contained the database host. |
| Corrections | The config block was removed from the docs response. |

#### 4. Default admin credentials (defended)

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A07 Identification and authentication failures |
| Severity | 0 |
| Description | The default admin `a@jwt.com` / `admin` was tried and rejected with an unknown-user response, because the seed password had been rotated after the initial deployment. |
| Images | Login as `a@jwt.com` / `admin` returned an authentication failure. |
| Corrections | None needed. The password had already been rotated. |

#### 5. SQL injection on login (defended)

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | pizza-service.prisberry.click |
| Classification | A03 Injection |
| Severity | 0 |
| Description | An `OR 1=1 --` payload in the login email was treated as a literal string and rejected. Queries are parameterized, so the payload never reached the SQL as code. |
| Images | Login with the injection payload returned an authentication failure. |
| Corrections | None needed. |

---

## Summary of learnings

The attacks that worked were design gaps, not coding mistakes. A forged token and a SQL injection both failed on both sites, because the framework and the JWT design handle those by default. What got through was logic the application has to get right on its own: trusting a price from the client, letting one email hold two accounts, handing a diner a vendor's support link, and answering an unlimited stream of login guesses. None of those is a hard bug to write. Each is a decision nobody made on purpose.

The sharpest example is pricing. pizza.prisberry.click sets each item's price from the menu and ignores what the client sends, so an order for a free pizza is quietly corrected. pizza.deck-network.com trusts the client, so the same request bought a pizza for nothing and then for negative money. Same framework, same starting code, opposite outcome. The difference is one server-side check.

The other lesson is about what you can see. The CORS flaw and the brute-force gap were both real, and neither left a mark that was easy to spot. The brute-force run sat inside a health check that fetches a page every thirty seconds, so fifteen hostile requests hid in thousands of routine ones. Finding it meant knowing the normal shape of the traffic first. Monitoring that only watches for errors won't catch an attack that gets clean 4xx answers, so a separate alert now watches for a burst of rejected logins.

Hardening isn't a phase at the end. The fixes here were small, and most of them were a single check or a single header. The cost of skipping them was a free pizza, a leaked database host, or an open door for password guessing.
