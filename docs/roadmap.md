# Roadmap

Status as of 2026-12-15. Tick `[x]` when a task is done, in the same pull request that completes it.

## How the program works

The generator is a Python program. It reads the intent file and writes one Cisco configuration file per router:

```
intents/example.json
   -> 1. load and validate the intent        (src/generator/intent.py)
   -> 2. compute addresses and router-ids     (src/generator/addressing.py)
   -> 3. build the config text of each router (src/generator/interfaces.py, igp.py, bgp.py, policies.py)
   -> 4. write output/R1.cfg, output/R2.cfg... (src/generator/writer.py)
```

`src/generator/main.py` runs the four steps in this order: `python -m src.generator.main intents/example.json`.
A second, separate script (`src/deploy/copy_bot.py`) copies the `.cfg` files into the GNS3 project.

Proposed file structure (to be confirmed by the team):

```
src/
  generator/
    main.py         entry point: runs steps 1 to 4
    intent.py       load the JSON, check it, raise clear errors
    addressing.py   split the pools, assign link addresses, loopbacks, router-ids
    interfaces.py   "interface ..." blocks
    igp.py          RIPng and OSPFv3 blocks
    bgp.py          "router bgp" block: iBGP, eBGP, aggregate
    policies.py     route-maps, communities, local-pref (stage 2)
    writer.py       write one .cfg per router
  deploy/
    copy_bot.py     copy the .cfg files into GNS3 (stage 3)
tests/              one test file per module (test_intent.py, test_addressing.py...)
intents/            intent files (example.json, three_as.json...)
output/             generated configs (not committed, in .gitignore)
```

Each Python task below means: write the function(s) in the given file, plus a small test in `tests/` that checks them.

## Stage 0 - Repository setup
- [x] Repository created, README with authors
- [x] AGENTS.md / CLAUDE.md (rules for AI use)
- [x] First intent model (`intent_example.js`)
- [x] Requirements specification, decisions and roadmap in `docs/`
- [x] Settle decisions D10 to D13, D16, D17, D21, D22, D23 (2026-12-15)
- [x] Rename `agents.md` -> `AGENTS.md`, `claude.md` -> `CLAUDE.md` (the `@AGENTS.md` import and GitHub are case-sensitive)
- [x] Rename `intent_example.js` -> `intents/example.json` (it is JSON, not JavaScript)
- [x] Update the example intent so that each `loopback_pool` is inside its `links_pool` (D23)
- [x] Create the folders `src/generator/`, `src/deploy/`, `tests/`, `intents/`
- [x] Create `.gitignore` (Python, `output/` folder, GNS3 files)
- [x] Create `.claude/settings.json` (CLAUDE.md says it exists, but it is not in the repository)
- [x] Enable branch protection on `main` (pull request required) on GitHub
- [ ] Settle the remaining decisions: D14, D15 (proposed), D18, D19, D20 (pending), ASN used in communities

## Stage 1 - Generator MVP (Python): from the intent to the .cfg files

Step 1: read the intent (`intent.py`)
- [ ] Function that loads the JSON file and returns a Python dictionary
- [ ] Validation function: unique router names and ASNs (R1), each interface used once (R2), every router in `links` exists in an AS, IGP fields present (R5), `loopback_pool` inside `links_pool` (R3b). On error: clear message, nothing written (AC3)
- [ ] Helper functions: "which AS is this router in?", "is this link internal or inter-AS?"

Step 2: compute the addresses (`addressing.py`)
- [ ] Function that splits a `links_pool` into /64 subnets, skipping the `loopback_pool` (R3)
- [ ] Function that gives each link a /64 and each end an address (`::1` / `::2`), internal links from the AS pool, inter-AS links from `inter_as_addressing` (R3)
- [ ] Function that gives each router a /128 loopback from the `loopback_pool`
- [ ] Keep the manual `address` / `loopback` values when they are given (R4)
- [ ] Function that computes the router-id `<n>.<n>.<n>.<n>` (R13)

Step 3: build the config text
- [ ] `interfaces.py`: `interface ...` block with `ipv6 address`, for each physical interface and for `Loopback0`
- [ ] `igp.py`: RIPng block (`ipv6 router rip`, `ipv6 rip <name> enable` on the interfaces)
- [ ] `igp.py`: OSPFv3 block (`ipv6 router ospf`, router-id, `ipv6 ospf <id> area <area>` on the interfaces)
- [ ] `igp.py`: inter-AS link prefix in the IGP, without an adjacency with the other AS (R6, D20)
- [ ] `bgp.py`: iBGP full mesh between loopbacks, `update-source Loopback0`, `send-community` (R7)
- [ ] `bgp.py`: eBGP neighbors on the inter-AS link addresses (R8)
- [ ] `bgp.py`: `network` for the `links_pool` aggregate and the static route to `Null0` (R14)

Step 4: write the files and run the whole program
- [ ] `writer.py`: assemble the blocks of each router and write `output/<router>.cfg`
- [ ] `main.py`: run steps 1 to 4 from the command line

Checks
- [ ] Tests: same intent twice gives identical files (AC2), the example gives 6 files (AC1)
- [ ] Load the generated files in GNS3: loopback-to-loopback pings (AC4), BGP sessions Established (AC5)

## Stage 2 - Policies and OSPF costs (Python, v2)
- [ ] Try by hand on 2 routers in GNS3: communities, `send-community`, route-maps (assignment 3.4.1), to know which commands the program must produce
- [ ] `policies.py`: function that finds the relationship (customer / peer / provider) between the local AS and a neighbor AS from `as_relationships`
- [ ] `policies.py`: inbound route-map per eBGP neighbor that sets local-pref (R9) and the community (R10) (AC6)
- [ ] `policies.py`: outbound route-map towards peers and providers that only lets customer routes and own routes through (R11) (AC7)
- [ ] `bgp.py`: attach the route-maps to the eBGP neighbors
- [ ] `igp.py`: `ipv6 ospf cost` on both interfaces of a link with `ospf_cost` (R12) (AC8)
- [ ] `intents/three_as.json`: test intent with 3 ASes (provider, customer, peer)

## Stage 3 - Deployment (Python)
- [ ] `copy_bot.py`: find each router's folder in the GNS3 project and copy its `.cfg` there as the startup config (AC9)
- [ ] Bonus: telnet script that sends the configuration to running routers

## Stage 4 - Delivery and defense
- [ ] README: installation, usage, intent format
- [ ] Document describing the validation method
- [ ] Oral defense preparation (every member can explain every part)
