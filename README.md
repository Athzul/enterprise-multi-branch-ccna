# Enterprise Multi-Branch Network Lab (PNETLab / Cisco IOL)

A multi-branch enterprise networking lab built on **PNETLab** simulating **1 HQ (Bandung)**, **2 Branches (Jakarta & Surabaya)**, and **Dual ISP** connectivity.

---

## Topology & Addressing Overview

- **Devices**: `11` Cisco IOL (L2/L3 routers & switches), `7` VPCS end hosts, and `1` Docker Alpine management host (`HQ-SRV-MGMT`)
- **VLSM IP Plan**: [docs/ip-plan.md](docs/ip-plan.md)
  - `3` sites: HQ (`10.10.0.0/16`), Branch 1 (`10.20.0.0/16`), Branch 2 (`10.30.0.0/16`)
  - `10` functional VLANs (+ native VLAN `999`)
  - `7` loopback addresses (`/32`)
  - `9` point-to-point links (`/30` — 2 internal HQ, 7 WAN/ISP)
- **Topology File**: `topologies/master-topology.unl`
- **Diagram**: `topologies/topology-physical.png`

---

## Implementation Progress (5 Phases)

| Phase | Directory | Scope | Status |
| :--- | :--- | :--- | :--- |
| **Phase 01** | [`phase-01-base-hardening/`](phase-01-base-hardening/) | Hostname, local auth (priv 15), `enable secret`, SSHv2 (RSA-2048), logging timestamps, MOTD banner across 11/11 devices | Complete & Verified |
| **Phase 02** | [`phase-02-switching-redundancy/`](phase-02-switching-redundancy/) | VLAN database, IEEE 802.1Q trunking (native VLAN 999), LACP EtherChannel (`Po1`), Rapid-PVST+, HSRP v2 (4 HQ SVIs), Router-on-a-Stick (BR1 & BR2) | Complete & Verified |
| **Phase 03** | `phase-03-routing-wan/` | Inter-site routing & Dual-ISP WAN | Upcoming |
| **Phase 04** | `phase-04-ip-services/` | DHCP, DNS, NTP, Syslog, and core IP services | Upcoming |
| **Phase 05** | `phase-05-security-hardening/` | ACLs, NAT, Layer-2 security, and hardening | Upcoming |

---

## Verification & Artifacts

Each completed phase includes:
- Full running configurations per device under `configs/`
- Raw CLI verification outputs (`show` commands & ping tests) under `verification/`
