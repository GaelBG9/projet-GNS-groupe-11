# Requirements specification (cahier des charges) - GNS3 Network Automation Project (group 11)

Authors: Gabriel Mayer Clary, Rares Oancea, Gaël Boennec Gordillo
Source: "3TC-GNS3 Network Automation Project" assignment (P. Francois, O. Iova, 2024-2025) and the intent model agreed by the team.
Date: 2026-12-15

---

## 1. Context

Configuring Cisco routers by hand is slow and error-prone: the same change (for example an address or a BGP session) has to be typed on several routers, and a single typo can break connectivity. Modern operators describe their network with an **intent** (a file that says *what* is wanted, not *how* it is configured) and a program generates the configurations.

The lab runs in GNS3 with Cisco routers and IPv6 addressing. The reference topology of the assignment has two ASes (Autonomous Systems, networks under a single administration): AS X running RIP and AS Y running OSPF, connected by eBGP links.

## 2. Objective

The team can describe a complete network in a single JSON file and automatically obtain one Cisco configuration file per router, ready to be loaded into GNS3, so that:
- every router can reach every other router (inside each AS and between ASes);
- BGP business policies (customer / peer / provider) are applied without writing them by hand.

## 3. Scope

**Included**
- Intent file format (JSON, version 1) for N ASes and N routers.
- Cisco IOS configuration generator (one `.cfg` per router): automatic or manual IPv6 addressing, loopbacks, RIPng or OSPFv3, iBGP, eBGP.
- BGP policies: local-preference based on the relationship, tagging with communities, filtering of advertisements towards peers and providers.
- OSPF cost per link.
- Validation of the intent before generation (clear errors).
- Deployment by automatic file copy into the GNS3 project ("drag and drop bot").
- Method for validating the generated configurations.

**Excluded**
- IPv4 (the project is IPv6 only).
- Non-Cisco equipment (Juniper, etc.).
- Graphical interface to edit the intent.
- Multiple OSPF areas per AS (a single area per AS).
- BGP route reflectors / confederations (iBGP is a full mesh, see D10).
- Telnet deployment: bonus only, after everything else.

## 4. Users and roles

| Role | Who | What they can do |
|---|---|---|
| Network operator | Any team member | Writes or modifies the intent, runs the generator and the deployment |
| Developer | All three members | Writes the generator code, reviews the others' pull requests |
| Evaluator | Teachers | Read the code, test the intent, ask questions during the oral defense |

## 5. Features (user stories)

**MVP**
1. As an operator, I want to describe the ASes, routers and links in a JSON file so that I never edit a configuration by hand.
2. As an operator, I want the program to automatically assign IPv6 addresses to links and loopbacks from a range per AS, so that I do not have to make the addressing plan by hand.
3. As an operator, I want the specified IGP (RIPng or OSPFv3) to be enabled on all routers of the AS, loopbacks included, so that loopbacks are reachable inside the AS.
4. As an operator, I want iBGP sessions (between loopbacks) and eBGP sessions (on inter-AS links) to be created so that the ASes exchange routes.
5. As an operator, I want one `<router>.cfg` file per router in an output folder so that I can load it into GNS3.

**v2**
6. As an operator, I want to declare the relationship between two ASes (peer or transit) so that local-pref and communities are configured automatically.
7. As an operator, I want only customer routes to be advertised to peers and providers, so that they do not get free transit through my network.
8. As an operator, I want to set the OSPF cost of a link to control the path taken by traffic.
9. As an operator, I want a script to copy each `.cfg` into the folder of the matching router in the GNS3 project.

**v3 (bonus)**
10. As an operator, I want to deploy the configuration over telnet without restarting the routers.

## 6. Data model (intent file)

```
intent
├── version (required, = 1)
├── ip_version (optional, 6)
├── bgp_policies (optional)
│   ├── local_pref        {customer, peer, provider}
│   └── community_values  {customer, peer, provider}  -> community "asn:value"
├── inter_as_addressing (optional)
│   └── links_pool        range for the links between ASes
├── autonomous_systems [list] (required)
│   └── asn, name?, igp{protocol, process_name|process_id+area},
│       addressing{links_pool, loopback_pool}, routers[{name, router_id?, loopback?}]
├── links [list] (required)
│   └── a{router, interface, address?}, b{...}, ospf_cost?
└── as_relationships [list] (optional)
    └── {type: "peer", as_a, as_b} | {type: "transit", provider, customer}
```

Relationships:
- A router belongs to exactly one AS (through its presence in that AS's `routers`).
- A link joins two interfaces of two routers. If both routers are in the same AS it is an **internal link**; otherwise it is an **inter-AS link** (eBGP).
- A relationship joins two ASes; border routers are derived from the inter-AS links.

Single source of truth: the router name is the key that ties `routers` and `links` together; a router's AS is not repeated anywhere else.

## 7. Business rules

- R1. Router names are unique across the whole intent. ASNs are unique.
- R2. The same router interface cannot appear in two links.
- R3. Automatic addressing: each internal link gets a /64 taken in order from its AS's `links_pool`, skipping the `loopback_pool`; each inter-AS link gets a /64 from `inter_as_addressing.links_pool`. Each loopback gets a /128 from its AS's `loopback_pool`.
- R3b. The `loopback_pool` of an AS must be contained in its `links_pool` (for example `links_pool` `2001:111:1::/48` and `loopback_pool` `2001:111:1:ffff::/64`). The validator rejects an intent where it is not. This way the `links_pool` aggregate advertised in BGP (R14) also covers the loopbacks.
- R4. If `address` or `loopback` are given by hand, they take priority over automatic assignment and must not overlap with it.
- R5. `igp.protocol` is `rip` (requires `process_name`) or `ospf` (requires `process_id` and `area`).
- R6. The IGP is enabled on internal interfaces and on the loopback. The prefix of each inter-AS link is also advertised in the IGP of both ASes, but no IGP adjacency is formed across the AS boundary (passive interface). This way internal routers know the eBGP next hop and `next-hop-self` is not used.
- R7. iBGP: a session between every pair of routers in the same AS (full mesh), using loopbacks as source (`update-source Loopback0`), with communities sent.
- R8. eBGP: a session between the physical addresses of both ends of each inter-AS link.
- R9. Default local-preference: customer 200 > peer 150 > provider 100 (values from the intent if given).
- R10. Routes received over eBGP are tagged with community `<local_asn>:<value>` according to the relationship with the neighbor (customer 100, peer 200, provider 300 by default).
- R11. Towards a peer or a provider, only routes tagged as "customer" and the AS's own routes are advertised. Towards a customer, everything is advertised.
- R12. `ospf_cost` only applies to internal links of an OSPF AS, on both interfaces of the link.
- R13. If `router_id` is not given, it is generated as `<n>.<n>.<n>.<n>`, where `n` is the position of the router in the intent (1-based, counted across all ASes in order). Example: the 4th router (R4) gets `4.4.4.4`. This limits automatic router-ids to 255 routers; router-ids must be unique across the whole intent.
- R14. Each AS advertises in BGP the aggregate of its `links_pool` (for example `2001:111:1::/48`), not the individual /64 link prefixes. Since loopbacks are inside the `links_pool` (R3b), this single prefix also makes them reachable from other ASes. On IOS, a `network` statement only advertises a prefix present in the routing table, so the aggregate needs a matching static route (to `Null0`) on the routers that originate it.

## 8. Acceptance criteria

- AC1. With `intent_example.json`, the program generates exactly 6 `.cfg` files (R1 to R6) without error.
- AC2. Running the generator twice on the same intent produces identical files (byte for byte).
- AC3. An intent with a router in `links` that does not exist in any AS produces an error naming the router, and no file is generated.
- AC4. On the Figure 1 topology (7 + 7 routers), after loading the configs, a `ping` from each router's loopback to the loopback of each of the other 13 routers succeeds (14 x 13 = 182 pings).
- AC5. `show bgp ipv6 unicast summary` shows every iBGP and eBGP session in the Established state (on Figure 1: 21 iBGP sessions per AS and at least 2 eBGP sessions, depending on the number of inter-AS links).
- AC6. In a customer AS, a route received from the provider has local-pref 100 and community `<asn>:300` (`show bgp ipv6 unicast <prefix>`).
- AC7. With three ASes, A (provider of B) and C (peer of B), A's routes do not appear in C's BGP table through B.
- AC8. When a link's `ospf_cost` is changed to 100, `show ipv6 route` shows the expected path change.
- AC9. The deployment bot puts each `.cfg` in the GNS3 folder of the right router; after a restart, `show running-config` contains the generated config.

## 9. Technical constraints

- Cisco routers in GNS3, IPv6 only. Interface names follow the `GigabitEthernetX/0` format used in the example intent (confirmed by the team).
- Generator language: Python 3.
- Intent format: JSON.
- GitHub repository `GaelBG9/projet-GNS-groupe-11`, one branch per feature, merges through pull requests reviewed by another member.
- Code, comments, commits and README in English.
- The rules in AGENTS.md about AI use: the AI explains and reviews, the team writes the code.

## 10. Decisions and rationale

See `docs/decisions.md` for details. Summary:
- Intent in JSON: simple structure, native parsing in Python.
- Automatic addressing with an optional manual override: covers both options of the assignment (3.2).
- ASes and routers as lists: the number of ASes is not fixed.
- Links declared only once, at the global level: the physical architecture has a single source of truth.
- Relationships between ASes rather than per session: a single line describes the business policy for every link between those two ASes.
- Generator in Python 3: the team's choice, and the standard `ipaddress` module handles the pools.
- iBGP full mesh: simplest option, sufficient for the topology size.
- Inter-AS link prefixes in the IGP instead of `next-hop-self`: internal routers can resolve the eBGP next hop.
- BGP advertises the aggregate of each AS's `links_pool`: one prefix per AS instead of one per link.
- Automatic router-id `<n>.<n>.<n>.<n>` from the router's position in the intent.
- `loopback_pool` inside `links_pool`: the BGP aggregate also covers the loopbacks, so they are reachable between ASes.

## 11. Milestones

- **MVP**: stories 1 to 5 (intent, addressing, IGP, iBGP/eBGP, .cfg files).
- **v2**: stories 6 to 9 (BGP policies, OSPF costs, deployment bot).
- **v3**: story 10 (telnet).

Detailed planning in `docs/roadmap.md`.

## 12. Open questions

1. **Communities**: is the community built with the local ASN or the neighbor's?
2. **Validation**: automatic ping/`show` script (over telnet) or a documented manual check?
3. **Inter-AS link in RIPng**: OSPFv3 supports `passive-interface`; for RIPng the mechanism that advertises the inter-AS prefix without sending updates to the other AS must be checked on the IOS image (for example `redistribute connected`).

Answered on 2026-12-15 (see `docs/decisions.md`): generator language (Python), BGP prefixes (links_pool aggregate), iBGP (full mesh), next hop (inter-AS links in the IGP), router-id (`<n>.<n>.<n>.<n>`), interface names (as in the example), RIP example (not needed), loopbacks (`loopback_pool` inside `links_pool`).
