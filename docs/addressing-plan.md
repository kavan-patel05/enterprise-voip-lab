# Addressing plan

## VLANs

| VLAN | Name | Used at |
|---|---|---|
| 10 | FINANCE | HQ |
| 20 | HR | HQ |
| 30 | ICT | HQ |
| 50 | SERVERS | HQ |
| 99 | MANAGEMENT | HQ and branches |
| 100 | VOICE | HQ and branches |
| 999 | NATIVE-UNUSED | All trunks and parked ports |
| 40 | SALES | Branch A |
| 60 | SUPPORT | Branch B |

VTP is transparent everywhere. VLANs are created locally.

## HQ subnets

In each subnet, .1 is the HSRP virtual address, `hq-core-01` is .2 and `hq-core-02` is .3.

| Subnet | VLAN |
|---|---|
| 10.0.10.0/24 | 10 Finance |
| 10.0.20.0/24 | 20 HR |
| 10.0.30.0/24 | 30 ICT |
| 10.0.50.0/24 | 50 Servers |
| 10.0.99.0/24 | 99 Management |
| 10.0.100.0/24 | 100 Voice |

| Host | Address |
|---|---|
| `hq-srv-01` | 10.0.50.10 |
| `hq-cme-01` | 10.0.100.10 |
| `hq-acc-fin-01` | 10.0.99.11 |
| `hq-acc-hr-01` | 10.0.99.12 |
| `hq-acc-ict-01` | 10.0.99.13 |
| `hq-acc-srv-01` | 10.0.99.14 |

DHCP pools on `hq-srv-01` start at .20 in each user subnet. The voice pool carries option 150 pointing to 10.0.100.10.

## Branches

| | Branch A (Sales) | Branch B (Support) |
|---|---|---|
| Data | 10.1.40.0/24 (VLAN 40) | 10.2.60.0/24 (VLAN 60) |
| Voice | 10.1.100.0/24 | 10.2.100.0/24 |
| Management | 10.1.99.0/24 | 10.2.99.0/24 |
| Router | .1 on each subnet | .1 on each subnet |
| Switch management | 10.1.99.2 | 10.2.99.2 |
| Call controller | 10.1.100.1 | 10.2.100.1 |

## Router loopbacks

| Device | Loopback |
|---|---|
| `hq-edge-01` | 10.255.0.1/32 |
| `hq-edge-02` | 10.255.0.2/32 |
| `hq-core-01` | 10.255.0.11/32 |
| `hq-core-02` | 10.255.0.12/32 |
| `isp-01` | 10.255.0.101/32 |
| `isp-02` | 10.255.0.102/32 |
| `pstn-01` | 10.255.0.31/32 |
| `br-a-rtr-01` | 10.255.0.21/32 |
| `br-b-rtr-01` | 10.255.0.22/32 |

## Point-to-point links

| Link | Subnet | Addresses |
|---|---|---|
| `hq-core-01` to `hq-edge-01` | 10.0.200.0/30 | .1 core, .2 edge |
| `hq-core-01` to `hq-edge-02` | 10.0.200.4/30 | .5 core, .6 edge |
| `hq-core-02` to `hq-edge-01` | 10.0.200.8/30 | .9 core, .10 edge |
| `hq-core-02` to `hq-edge-02` | 10.0.200.12/30 | .13 core, .14 edge |
| `isp-01` to `hq-edge-01` | 172.16.0.0/30 | .1 isp, .2 edge |
| `isp-02` to `hq-edge-02` | 172.16.0.4/30 | .5 isp, .6 edge |
| `isp-01` to `isp-02` | 172.16.0.8/30 | .9 and .10 |
| Branch A primary (`isp-01`) | 172.16.0.12/30 | .13 isp, .14 branch |
| Branch A backup (`isp-02`, cost 100) | 172.16.0.16/30 | .17 isp, .18 branch |
| Branch B primary (`isp-02`) | 172.16.0.20/30 | .21 isp, .22 branch |
| Branch B backup (`isp-01`, cost 100) | 172.16.0.24/30 | .25 isp, .26 branch |
| `isp-01` to `pstn-01` | 172.16.0.28/30 | .29 isp, .30 pstn |

## Simulated PSTN

| Item | Value |
|---|---|
| Phone network | 198.51.100.0/24 (reserved documentation range), router .1, DHCP from .20 |
| Carrier number | 6001 |
| Dial-peers on each site router | `6...` to 10.255.0.31 |
| Dial-peers on `pstn-01` | `1...`, `2...`, `3...` to 10.0.100.10; `4...` to 10.255.0.21; `5...` to 10.255.0.22 |

## Key cabling

| From | To |
|---|---|
| `hq-core-01` Gi1/0/1-2 | `hq-core-02` Gi1/0/1-2 (EtherChannel `Po1`, LACP) |
| Each access switch Gi0/1 | `hq-core-01` (Gi1/0/3 Finance, 4 Servers, 5 HR, 6 ICT) |
| Each access switch Gi0/2 | `hq-core-02` (same port numbers) |
| `hq-core-01` / `hq-core-02` Gi1/0/21 | `hq-edge-01` Gi0/0 / Gi0/1 |
| `hq-core-01` / `hq-core-02` Gi1/0/22 | `hq-edge-02` Gi0/0 / Gi0/1 |
| `hq-edge-01` Gi0/2 | `isp-01` Gi1/0/1 |
| `hq-edge-02` Gi0/2 | `isp-02` Gi1/0/1 |
| `isp-01` Gi1/0/24 | `isp-02` Gi1/0/24 |
| `hq-cme-01` Fa0/0 | `hq-acc-srv-01` Fa0/3 (voice VLAN) |
| `isp-01` Gi1/0/4 | `pstn-01` Fa0/0 |
| `pstn-01` Fa0/1 | `pstn-sw-01` Fa0/1 |
| PSTN phone | `pstn-sw-01` Fa0/2 |
