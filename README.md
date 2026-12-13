# enterprise-voip-lab

A multi-site VoIP design built in two parts.

**Part 1: Cisco Packet Tracer.** An HQ campus with a redundant core, two branch sites connected over a routed WAN, Cisco CME at each site, and an edge router with NAT and a simulated PSTN.

**Part 2: Real SIP lab.** Asterisk on Ubuntu with softphones, used for the work Packet Tracer cannot do: real SIP signalling, TLS/SRTP, and packet capture analysis. A cloud deployment on AWS follows.

## Status

Work in progress. See the commit history for current progress.

## Repository layout

| Directory | Contents |
|---|---|
| `01-packet-tracer/` | Packet Tracer file and exported device configurations |
| `02-asterisk-lab/` | Asterisk configuration and lab notes |
| `03-python-tools/` | Utilities for analysis and provisioning |
| `04-aws/` | Cloud deployment |
| `docs/` | Design, addressing, dial plan, test results |
| `screenshots/` | Evidence captured during testing |

## Scope and limitations

Packet Tracer does not support real SIP trunks, TLS/SRTP, or voice quality measurement. Those parts are covered in the Asterisk lab.
