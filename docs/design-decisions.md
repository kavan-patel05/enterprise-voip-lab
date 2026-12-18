# Design decisions

## Two-switch routed core

HQ uses two Layer 3 switches joined by a two-link LACP bundle (`Po1`). The campus is small enough that a separate distribution layer would add devices without adding resilience. Either core can fail and every VLAN keeps a gateway.

## Access uplinks are not bundled

Each access switch has one uplink to each core. Those two links go to different switches, so they cannot form an EtherChannel without a multi-chassis feature these platforms do not have. Rapid PVST+ blocks one uplink per VLAN and the other takes over on failure. The bundle is used only where both links go to the same neighbour, between the cores.

## Spanning-tree root on `hq-core-01`

`hq-core-01` has priority 4096 and `hq-core-02` 8192, so the root is chosen on purpose and is never decided by MAC address. The root is the same switch that is the active HSRP gateway, so traffic to the gateway does not cross the core link.

## HSRP version 2, one group per VLAN

Group number equals VLAN ID, which makes `show standby brief` readable at a glance. `hq-core-01` has priority 110 with preempt and takes the active role after a recovery. Version 2 is used because it supports the full VLAN range.

## Separate voice VLAN

Phones sit in VLAN 100 and the PC behind each phone stays in its data VLAN. That keeps voice traffic apart from user traffic for filtering and later QoS, and a phone moves between ports without reconfiguration.

## Central DHCP at HQ, local DHCP at branches

HQ VLANs get addresses from `hq-srv-01` through a relay on the gateways. Branches serve their own addresses from the branch router so a branch keeps working if the WAN is down. Voice pools carry option 150 so phones find their call controller.

## One CME per site

HQ and each branch run their own Cisco Unified CME. A branch can place local calls with the WAN down, and a failure at one site does not affect the others. HQ has a single call controller, which is a known limitation.

## Extensions bound to MAC addresses

Each `ephone` entry names a phone's MAC address and its extension. Automatic assignment gave extensions in registration order, so a phone's number depended on boot timing. Binding by MAC fixes each number to the device. `no auto-reg-ephone` stops an unknown phone from registering.

## Dial-peers point to loopbacks

Inter-site dial-peers target the remote router's loopback, not a WAN interface. The loopback stays reachable over either WAN path, so a link failure does not break call signalling.

## OSPF, single area

OSPF area 0 runs on the cores, edges, providers and branch routers. With about ten routers there is nothing to gain from multiple areas. `passive-interface default` is used so no OSPF messages leave toward users, and router IDs come from loopbacks so they never change when an interface goes down.

## Two providers, branches split between them

Branch A uses `isp-01` as primary and `isp-02` as backup. Branch B is the reverse. The backup links have `ip ospf cost 100`, so they carry traffic only when the primary is down. Splitting the branches spreads load and means one provider outage does not take both branches onto their backup path.

## Two edge routers, each cross-connected to both cores

Each edge router reaches both cores over routed /30 links. A core or an edge failure leaves at least one working path to the providers. Each edge router attaches to one provider, and the providers are linked to each other.

## Voice-VLAN ACL on the data gateways

An extended ACL on VLANs 10, 20 and 30 blocks data hosts from reaching the voice subnet. It is not applied on VLAN 50, because the DHCP server's replies to phones travel through that VLAN and would be blocked.

## Layer 2 hardening

VTP is transparent, native VLAN 999 is unused for data, unused ports are shut and parked in VLAN 999, and phone ports use PortFast, BPDU guard and sticky port security with a maximum of three addresses (phone, PC, and one spare).

## Hardware

The 2911 does not support `telephony-service` in Packet Tracer, so it is used only as an edge router. The call controllers are 2811 routers, with an NM-1FE-TX module added on the branches for a third port. The provider devices are 3650 switches with routed ports, to get enough Gigabit interfaces.

## Simulated carrier

The public telephone network is represented by `pstn-01`, a router with its own call control and one phone, attached to `isp-01` over a /30. It advertises its phone network and its loopback into OSPF, so call audio can travel directly between the phones from any site.

Every site router has a dial-peer for the 6xxx range that points at the carrier's loopback. `pstn-01` has dial-peers back to HQ and both branches, so a call placed from the carrier phone reaches any site.

I first tried a 9 access code with the digit stripped before the call reached the carrier. The simulator does not accept `forward-digits` on VoIP dial-peers, and an eight-digit number beginning with 9 did not connect even when the carrier number was changed to match. A four-digit number did connect, so the carrier uses the 6xxx range. I did not isolate why the longer number fails.

The PSTN phone sits behind a small switch. Cabled directly to the router, the phone stayed at "Configuring VLAN" and never registered.
