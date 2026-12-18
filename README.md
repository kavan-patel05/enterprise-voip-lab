# enterprise-voip-lab

A multi-site enterprise voice network built in Cisco Packet Tracer. It has a redundant headquarters campus, two providers, and two branch offices that each run their own call control. Every site can call every other site, and the design is tested against link and gateway failures.

## Scope

- HQ campus with a two-switch routed core, dual-homed access switches, and three departments (Finance, HR, ICT)
- Per-VLAN gateway redundancy with HSRP
- Central DHCP at HQ with relay, local DHCP at the branches
- Cisco Unified CME at HQ and at each branch, with extensions bound to phone MAC addresses
- Two HQ edge routers and two provider routers running OSPF
- Two branches (Sales, Support), each with a primary and a backup WAN path through different providers
- A numbered dial plan across all three sites
- A simulated public telephone network (PSTN) reachable from every site

## Topology

![Topology](screenshots/topology.png)

| Site | Role | Devices |
|---|---|---|
| HQ | Core | `hq-core-01`, `hq-core-02` (3650-24PS) |
| HQ | Access | `hq-acc-fin-01`, `hq-acc-hr-01`, `hq-acc-ict-01`, `hq-acc-srv-01` (2960-24TT) |
| HQ | Services | `hq-srv-01` (DHCP, DNS), `hq-cme-01` (2811, call control) |
| HQ | Edge | `hq-edge-01`, `hq-edge-02` (2911) |
| WAN | Providers | `isp-01`, `isp-02` (3650-24PS used as routers) |
| Branch A (Sales) | Router, switch | `br-a-rtr-01` (2811), `br-a-sw-01` (2960-24TT) |
| Branch B (Support) | Router, switch | `br-b-rtr-01` (2811), `br-b-sw-01` (2960-24TT) |
| PSTN (simulated) | Carrier | `pstn-01` (2811), `pstn-sw-01` (2960-24TT), one IP phone |

Each department and branch has three IP phones, three PCs and one printer. Phones use a PC pass-through port, so one switch port carries both.

## Addressing and dial plan

The full plan is in [docs/addressing-plan.md](docs/addressing-plan.md). In short:

| Range | Used by |
|---|---|
| 1xxx | HQ Finance |
| 2xxx | HQ HR |
| 3xxx | HQ ICT |
| 4xxx | Branch A (Sales) |
| 5xxx | Branch B (Support) |
| 6xxx | Simulated PSTN |

## Design

The reasoning behind each choice (STP root placement, why access uplinks are not bundled, why dial-peers target loopbacks, and so on) is in [docs/design-decisions.md](docs/design-decisions.md).

## Verification

Every test has its steps and expected result in [docs/test-log.md](docs/test-log.md). It covers EtherChannel, spanning tree, HSRP failover, DHCP relay, the voice-VLAN ACL, OSPF adjacencies, branch WAN failover, and call setup between all sites.

## Troubleshooting

Faults hit during the build, with symptom, method, root cause and fix, are in [docs/troubleshooting-log.md](docs/troubleshooting-log.md).

## Known limitations

- Packet Tracer phones use SCCP. SIP, TLS and SRTP are not available in the simulator.
- Voice quality (jitter, loss, MOS) cannot be measured in Packet Tracer.
- `hq-cme-01` is a single call controller for HQ. Losing it stops HQ telephony; branches keep working on their own routers.
- The voice-VLAN ACL filters traffic entering from the three HQ data VLANs only. Traffic arriving from the WAN is not filtered.
- The provider routers are 3650 switches running routed ports, used to get enough Gigabit interfaces.
- The PSTN is one router with one phone, attached to `isp-01` only. The simulator cannot strip an access code from the dialled number on a VoIP dial-peer, so the carrier is reached with a 6xxx prefix instead of a 9 access code.
- QoS is not applied.

## Reproducing

1. Open `01-packet-tracer/enterprise-voip.pkt` in Packet Tracer 9.x.
2. Every device configuration is saved in the file. Open a device's CLI tab and run `show running-config` to read it.
3. Addresses, VLANs and cabling are listed in [docs/addressing-plan.md](docs/addressing-plan.md) if you want to rebuild the network by hand.
