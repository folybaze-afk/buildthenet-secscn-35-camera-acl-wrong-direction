[Completion summary and commands](COMPLETION.md)

# New camera VLAN policy blinded the NMS

_Level: intermediate — Network Security & Firewalls — Extended ACLs · ACL Direction · IoT Segmentation · CCTV_

**Status: Verified.** Completed on 2026-12-24; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-24. Built in a simulation — no physical or production equipment was involved.

## Scenario

To pass an audit finding ("camera VLAN can reach the internet"), a junior engineer wrote ACL 140 on TCS-CORE-RTR01 and applied it to the camera gateway GigabitEthernet0/1.40. The finding is closed, but since the change the NMS shows TCS-CAM-LOBBY01 down, although TCS-NVR01 is still recording it. Fix the policy so it does what it was written to do.

### Why it matters

Inbound on a VLAN gateway filters what the VLAN's hosts send; outbound filters what is sent to them. A camera egress policy applied outbound drops every session toward the cameras (monitoring included) and only appears to stop egress because the replies die.

ATT&CK risk · T1071.001 Web Protocols. Compare outbound web sessions with approved camera updates before escalation.

Save the current configuration, confirm the approved change and rollback plan, then test both restricted and required paths. Review any residual exposure.

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | TCS-NMS01 can monitor TCS-CAM-LOBBY01 again. | Passed | Sandbox check |
| 2 | The camera still cannot reach the internet or the file server. | Passed | Sandbox check |
| 3 | The camera still streams to TCS-NVR01. | Passed | Sandbox check |
| 4 | Nothing else breaks: staff on both floors still reach TCS-FILE-SRV01 and the internet, finance still reaches TCS-APP-SRV01, the NMS still reaches every switch over SSH, and customers still reach the website over HTTPS. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| ISP-PE1 | GigabitEthernet0/0 | 203.0.113.1/29 | 255.255.255.248 | routed |  |
| ISP-PE1 | GigabitEthernet0/1 | 198.51.100.1/24 | 255.255.255.0 | routed |  |
| INET-HOST | FastEthernet0 | 198.51.100.66/24 | 255.255.255.0 | VLAN 1 | 198.51.100.1 |
| TCS-EDGE-RTR01 | GigabitEthernet0/0 | 203.0.113.2/29 | 255.255.255.248 | routed |  |
| TCS-EDGE-RTR01 | GigabitEthernet0/1 | 10.55.254.1/30 | 255.255.255.252 | routed |  |
| TCS-EDGE-FW01 | GigabitEthernet0/0 | 10.55.254.2/30 | 255.255.255.252 | routed |  |
| TCS-EDGE-FW01 | GigabitEthernet0/1 | 10.55.0.1/30 | 255.255.255.252 | routed |  |
| TCS-EDGE-FW01 | GigabitEthernet0/2 | 172.16.55.1/24 | 255.255.255.0 | routed |  |
| TCS-WEB-DMZ01 | FastEthernet0 | 172.16.55.10/24 | 255.255.255.0 | VLAN 1 | 172.16.55.1 |
| TCS-CORE-RTR01 | GigabitEthernet0/0 | 10.55.0.2/30 | 255.255.255.252 | routed |  |
| TCS-CORE-RTR01 | GigabitEthernet0/1.10 | 10.55.10.1/24 | 255.255.255.0 | routed |  |
| TCS-CORE-RTR01 | GigabitEthernet0/1.20 | 10.55.20.1/24 | 255.255.255.0 | routed |  |
| TCS-CORE-RTR01 | GigabitEthernet0/1.30 | 10.55.30.1/24 | 255.255.255.0 | routed |  |
| TCS-CORE-RTR01 | GigabitEthernet0/1.40 | 10.55.40.1/24 | 255.255.255.0 | routed |  |
| TCS-CORE-RTR01 | GigabitEthernet0/1.99 | 10.55.99.1/24 | 255.255.255.0 | routed |  |
| TCS-DIST-SW01 | Vlan99 | 10.55.99.2/24 | 255.255.255.0 | routed |  |
| TCS-ACC-SW01 | Vlan99 | 10.55.99.3/24 | 255.255.255.0 | routed |  |
| TCS-ACC-SW02 | Vlan99 | 10.55.99.4/24 | 255.255.255.0 | routed |  |
| TCS-FILE-SRV01 | FastEthernet0 | 10.55.30.10/24 | 255.255.255.0 | VLAN 1 | 10.55.30.1 |
| TCS-NMS01 | FastEthernet0 | 10.55.99.50/24 | 255.255.255.0 | VLAN 1 | 10.55.99.1 |
| TCS-PC-USR01 | FastEthernet0 | 10.55.10.21/24 | 255.255.255.0 | VLAN 1 | 10.55.10.1 |
| TCS-PC-FIN01 | FastEthernet0 | 10.55.20.31/24 | 255.255.255.0 | VLAN 1 | 10.55.20.1 |
| TCS-PC-USR02 | FastEthernet0 | 10.55.10.22/24 | 255.255.255.0 | VLAN 1 | 10.55.10.1 |
| TCS-PC-FIN02 | FastEthernet0 | 10.55.20.32/24 | 255.255.255.0 | VLAN 1 | 10.55.20.1 |
| TCS-CAM-LOBBY01 | FastEthernet0 | 10.55.40.41/24 | 255.255.255.0 | VLAN 1 |  |
| TCS-NVR01 | FastEthernet0 | 10.55.40.10/24 | 255.255.255.0 | VLAN 1 | 10.55.40.1 |
| TCS-ACC-SW03 | Vlan99 | 10.55.99.5/24 | 255.255.255.0 | routed |  |
| TCS-ACC-SW04 | Vlan99 | 10.55.99.6/24 | 255.255.255.0 | routed |  |
| TCS-SRV-SW01 | Vlan99 | 10.55.99.7/24 | 255.255.255.0 | routed |  |
| TCS-DC01 | FastEthernet0 | 10.55.30.5/24 | 255.255.255.0 | VLAN 1 | 10.55.30.1 |
| TCS-APP-SRV01 | FastEthernet0 | 10.55.30.20/24 | 255.255.255.0 | VLAN 1 | 10.55.30.1 |
| TCS-BKP-SRV01 | FastEthernet0 | 10.55.30.40/24 | 255.255.255.0 | VLAN 1 | 10.55.30.1 |
| TCS-PC-USR03 | FastEthernet0 | 10.55.10.23/24 | 255.255.255.0 | VLAN 1 | 10.55.10.1 |
| TCS-PC-USR04 | FastEthernet0 | 10.55.10.24/24 | 255.255.255.0 | VLAN 1 | 10.55.10.1 |
| TCS-PC-FIN03 | FastEthernet0 | 10.55.20.33/24 | 255.255.255.0 | VLAN 1 | 10.55.20.1 |
| TCS-PRN-FL2-01 | FastEthernet0 | 10.55.10.71/24 | 255.255.255.0 | VLAN 1 | 10.55.10.1 |
| TCS-AP-FL2-01 | GigabitEthernet0 | 10.55.99.31/24 | 255.255.255.0 | VLAN 1 |  |
| TCS-PC-USR05 | FastEthernet0 | 10.55.10.25/24 | 255.255.255.0 | VLAN 1 | 10.55.10.1 |
| TCS-PC-USR06 | FastEthernet0 | 10.55.10.26/24 | 255.255.255.0 | VLAN 1 | 10.55.10.1 |
| TCS-PC-FIN04 | FastEthernet0 | 10.55.20.34/24 | 255.255.255.0 | VLAN 1 | 10.55.20.1 |
| TCS-PRN-FL2-02 | FastEthernet0 | 10.55.10.72/24 | 255.255.255.0 | VLAN 1 | 10.55.10.1 |
| TCS-AP-FL2-02 | GigabitEthernet0 | 10.55.99.32/24 | 255.255.255.0 | VLAN 1 |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. <removed>

- [ISP-PE1](configs/ISP-PE1.txt)
- [TCS-EDGE-RTR01](configs/TCS-EDGE-RTR01.txt)
- [TCS-EDGE-FW01](configs/TCS-EDGE-FW01.txt)
- [TCS-CORE-RTR01](configs/TCS-CORE-RTR01.txt)
- [TCS-DIST-SW01](configs/TCS-DIST-SW01.txt)
- [TCS-ACC-SW01](configs/TCS-ACC-SW01.txt)
- [TCS-ACC-SW02](configs/TCS-ACC-SW02.txt)
- [TCS-ACC-SW03](configs/TCS-ACC-SW03.txt)
- [TCS-ACC-SW04](configs/TCS-ACC-SW04.txt)
- [TCS-SRV-SW01](configs/TCS-SRV-SW01.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io)
