# Decision log

Each decision has: date, status (Accepted / Proposed / Pending), what was decided and why.
A "Proposed" decision needs the team's approval before it becomes "Accepted".

| # | Date | Status | Decision | Why |
|---|---|---|---|---|
| D1 | 2026-12-15 | Accepted | Intent in **JSON**, required field `version: 1` | Parsed directly in Python (`json`), and the version number lets us change the format later without breaking older intents. |
| D2 | 2026-12-15 | Accepted | **IPv6** only | Required by the lab. |
| D3 | 2026-12-15 | Accepted | `autonomous_systems` and `routers` are **lists**: N ASes, N routers | AGENTS.md: the number of ASes is not fixed. |
| D4 | 2026-12-15 | Accepted | **Automatic addressing** from pools (`links_pool`, `loopback_pool` per AS, `inter_as_addressing.links_pool` for links between ASes), with an optional **manual override** (`address`, `loopback`) | Covers both options of the assignment (3.2) and avoids typing dozens of addresses by hand. |
| D5 | 2026-12-15 | Accepted | **Links** are declared only once, in a global `links` list with two ends `a` and `b` | The physical architecture (3.1) has a single source of truth; an inter-AS link is recognized because its ends belong to different ASes. |
| D6 | 2026-12-15 | Accepted | IGP per AS: `rip` (`process_name`) or `ospf` (`process_id`, `area`) | Assignment 3.3: the intent describes the IGP of each AS. |
| D7 | 2026-12-15 | Accepted | Optional `ospf_cost` per link | Assignment 3.4.2. |
| D8 | 2026-12-15 | Accepted | Relationships between ASes in `as_relationships`: `peer` (symmetric) or `transit` (provider/customer) | One line describes the policy between two ASes; `transit` with `provider`/`customer` removes any ambiguity about who is who. |
| D9 | 2026-12-15 | Accepted | Global `bgp_policies`: local-pref 200/150/100 and communities 100/200/300 | Prefers customer > peer > provider (assignment 3.4.1); values are configurable. |
| D10 | 2026-12-15 | Accepted | iBGP in **full mesh** between loopbacks | Simplest option and sufficient for 7 routers per AS. Route reflectors are excluded. |
| D11 | 2026-12-15 | Accepted | eBGP over the **physical addresses** of the inter-AS link | Standard practice: the eBGP neighbor is directly connected, no multihop needed. |
| D12 | 2026-12-15 | Accepted | The prefix of each **inter-AS link is advertised in the IGP** of both ASes (passive interface, no adjacency with the other AS); no `next-hop-self` | Internal routers must be able to resolve the eBGP next hop (the address of the inter-AS link). Putting the link in the IGP solves it without touching the iBGP sessions. |
| D13 | 2026-12-15 | Accepted | Generator in **Python 3**, no external dependencies except for tests | The `ipaddress` module from the standard library splits the pools into /64 and /128. |
| D14 | 2026-12-15 | Proposed | Validate the intent **before** generating, and write nothing if there is an error | A half-finished run would leave inconsistent configs in GNS3. |
| D15 | 2026-12-15 | Proposed | Deterministic output (same input, same files) | Allows comparison with `git diff` and automated testing. |
| D16 | 2026-12-15 | Accepted | Each AS advertises in BGP the **aggregate of its `links_pool`** (with a static route to `Null0` so that the `network` statement matches) | One prefix per AS instead of one per link: smaller BGP tables, and the internal link plan is not exposed. Loopbacks are covered too (D23). |
| D17 | 2026-12-15 | Accepted | Automatic router-id `<n>.<n>.<n>.<n>`, `n` = position of the router in the intent (1-based, across all ASes); `router_id` in the intent overrides it | OSPFv3 and BGP need a 32-bit IPv4-style router-id even though the network is IPv6. The rule is deterministic and readable (R4 -> 4.4.4.4). Limit: 255 routers. |
| D18 | - | Pending | Main deployment method | File copy bot (de facto mandatory) and telnet (bonus). |
| D19 | - | Pending | Validation method (automatic or manual pings and `show` commands) | The assignment asks us to define the validation approach. |
| D20 | - | Pending | Mechanism to advertise the inter-AS prefix in RIPng without an adjacency with the other AS | `passive-interface` exists for OSPFv3; for RIPng it must be checked on the IOS image (for example `redistribute connected`). |
| D21 | 2026-12-15 | Accepted | Interface names follow the example intent (`GigabitEthernetX/0`) | Confirmed by the team to match the GNS3 routers. |
| D22 | 2026-12-15 | Accepted | No separate example intent with RIP | Not needed by the team; the generator must still support `rip` (assignment: AS X runs RIP). |
| D23 | 2026-12-15 | Accepted | The **`loopback_pool` must be inside the `links_pool`** of the same AS; link /64s are allocated while skipping it | With D16 only the `links_pool` aggregate is advertised in BGP: loopbacks must be inside it to be reachable from other ASes (AC4). One prefix per AS covers everything. |

## Notes on the intent model

- The example has 3 + 3 routers; the Figure 1 intent (7 + 7) should be added as the main test case.
- The `community_values` field becomes `"<asn>:<value>"`. We still need to decide whether `<asn>` is the local AS (the most common choice: the AS that sets the tag).
- `ospf_cost` on an inter-AS link or in a RIP AS makes no sense: the validator should warn about it.
- The example intent does not follow D23 yet: `loopback_pool` `2001:111:ff::/64` is outside `links_pool` `2001:111:1::/48` (same for AS 112). It must be changed, for example to `2001:111:1:ffff::/64`.
