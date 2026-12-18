# Troubleshooting log

## 1. Call controller cannot reach its gateway

**Symptom.** `hq-cme-01` could not ping its gateway `10.0.100.1` or the server. Other VLAN 100 devices worked.

**Method.** The switch port configuration looked correct (`show vlan brief` showed the voice VLAN on `Fa0/3`). I took the router's MAC address from `show interfaces` and searched for it with `show mac address-table` on `hq-acc-srv-01`.

**Finding.** The MAC was learned on `Fa0/2` in VLAN 50, not on `Fa0/3` in VLAN 100.

**Root cause.** The cable was in the wrong switch port. The router had a voice-VLAN address on a server-VLAN port, so it could not reach its gateway.

**Fix.** Moved the cable to `Fa0/3`.

**Verification.** `ping 10.0.100.1` and `ping 10.0.50.10` from the router replied, and `Fa0/3` held the router's MAC in VLAN 100.

## 2. Busy tone when calling an extension

**Symptom.** `hq-fin-ph-01` dialled 1002 and got a busy tone.

**Method.** Read the extension shown on each phone's display.

**Root cause.** Extensions were handed out by `auto assign` in registration order, so the phone dialling 1002 had been given 1002 itself.

**Fix.** Read the MAC of each phone from the switch tables and the `ephone` entries, then bound each extension to a specific MAC with `button` assignments. Disabled automatic assignment and automatic registration.

**Verification.** Calls between departments connected, and extension assignment no longer depended on boot order.

## 3. Router without CME support

**Symptom.** `telephony-service` returned `Invalid input` on the 2911.

**Root cause.** The 2911 image in Packet Tracer does not include the CME feature set.

**Fix.** Used 2911 routers only as edge routers. Used 2811 routers as call controllers, with an NM-1FE-TX module on the branches for a third Fast Ethernet port.

**Verification.** `telephony-service` is accepted on the 2811s and phones register.

## 4. Wrong interface type in commands

**Symptom.** Interface commands for the call controller were rejected, and addresses could not be set.

**Root cause.** The commands used `gigabitEthernet 0/0`, but the router is a 2811 with Fast Ethernet ports only.

**Fix.** Used `fastEthernet 0/0`. Checked `show ip interface brief` for the real names before configuring any new device.

**Verification.** The interface came up with the intended address.

## 5. IP phone stays at "Configuring VLAN"

**Symptom.** The PSTN phone showed "Configuring VLAN" and received no address. `show ip dhcp binding` on `pstn-01` was empty.

**Method.** Confirmed the DHCP pool was correct and the router interface was up. Checked the MAC table on the new switch.

**Root cause.** The phone was cabled directly to the router. It waits for a switch to tell it which voice VLAN to use and never got an answer.

**Fix.** Placed a switch between the router and the phone, then restarted the phone.

**Verification.** The phone registered and displayed its number.

## 6. Calls to the carrier return "unknown number"

**Symptom.** Dialling the carrier number from an HQ phone gave an unknown-number message, while calls between all other sites worked.

**Method.** Confirmed the dial-peer on `hq-cme-01` and the route to the carrier loopback. Gave the carrier phone a temporary four-digit number with a matching dial-peer. Also tried calling in the other direction from the carrier phone.

**Findings.** The temporary four-digit number connected, so the route and signalling from HQ to the carrier work. The simulator rejected `forward-digits`, so the 9 access code could not be removed from the dialled number. An eight-digit number starting with 9 did not connect even when the carrier number matched it. Calls from the carrier phone needed dial-peers on `pstn-01` for each site.

**Fix.** Carrier number set to 6001 with a `6...` dial-peer on every site router, and dial-peers added on `pstn-01` for 1xxx to 5xxx.

**Verification.** Calls to 6001 connect from HQ and both branches, and calls from the carrier phone connect to all three sites.
