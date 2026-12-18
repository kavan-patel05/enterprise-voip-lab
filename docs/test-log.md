# Test log

All tests were run in Packet Tracer 9.x against the saved topology. Each result was checked on the device CLI.

| ID | Test | Steps | Expected | Result |
|---|---|---|---|---|
| T01 | Core EtherChannel | `show etherchannel summary` on both cores | `Po1` in `SU` state, LACP, `Gi1/0/1` and `Gi1/0/2` both `P` | Pass |
| T02 | Access uplink failover | Shut `hq-core-02` Gi1/0/3, observe `hq-acc-fin-01`, then restore | Traffic continues on `Gi0/1`, recovers after restore | Pass |
| T03 | Spanning-tree root | `show spanning-tree vlan 10` on the core and on `hq-acc-fin-01` | `hq-core-01` is root; access switch has one root-forwarding and one alternate-blocking uplink | Pass |
| T04 | HSRP roles | `show standby brief` on both cores | `hq-core-01` active and `hq-core-02` standby for all six groups | Pass |
| T05 | HSRP failover | Shut the VLAN 99 interface on `hq-core-01` | `hq-core-02` becomes active, pings to the gateway continue | Pass |
| T06 | DHCP relay | `ipconfig` on Finance, HR and ICT PCs | Address, gateway and DNS from the correct pool | Pass |
| T07 | Inter-VLAN routing | Ping the server and PCs in other VLANs from a PC | Replies | Pass |
| T08 | Voice-VLAN ACL | From a Finance PC ping `10.0.100.10`; ping `10.0.50.10`; place a call; reboot a phone | First ping fails, server ping works, call connects, phone gets an address | Pass |
| T09 | Cross-department call | `1001` dials `3001` with the ACL applied | Call connects | Pass |
| T10 | Edge OSPF | `show ip ospf neighbor` and `show ip route ospf` on both edges; ping `10.0.50.10` | Two FULL neighbours per edge, HQ subnets via both cores, ping replies | Pass |
| T11 | Provider OSPF | Neighbours on `isp-01`, route table, ping from `isp-02` to `10.0.50.10` | FULL neighbours, HQ subnets learned, ping replies through `hq-edge-02` | Pass |
| T12 | Branch A WAN failover | Route and traceroute from `br-a-rtr-01`; shut its primary link; check route and ping; restore | Primary used normally; backup via `isp-02` after failure; primary returns after restore | Pass |
| T13 | Branch A LAN | `ipconfig` on a branch PC; ping HQ server and an HQ PC | Address `10.1.40.x`, replies | Pass |
| T14 | Branch A calls | Branch to HQ, HQ to branch, local branch call | All connect | Pass |
| T15 | Branch B calls | Branch B to HQ, HQ to Branch B, Branch B to Branch A, Branch A to Branch B, local | All connect | Pass |
| T16 | PSTN routing | `show ip ospf neighbor` on `pstn-01`; ping `10.0.50.10` from `pstn-01`; ping `10.255.0.31` from `hq-cme-01` | One FULL neighbour (`isp-01`), both pings reply | Pass |
| T17 | Calls to the PSTN | `6001` dialled from an HQ phone, a Branch A phone and a Branch B phone | PSTN phone rings and the call connects | Pass |
| T18 | Calls from the PSTN | PSTN phone dials an HQ, a Branch A and a Branch B extension | Each call connects | Pass |

## Evidence

### T01: core EtherChannel

![show etherchannel summary on hq-core-01 showing Po1 in use with both members bundled](../screenshots/etherchannel-summary.png)

### T02: access uplink failover

![hq-core-02 Gi1/0/3 link down, circled, while hq-acc-fin-01 continues on its other uplink](../screenshots/uplink-failover.png)
