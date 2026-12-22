# Phase 02 – Switching & Redundancy

**Status:** Complete & verified in PNETLab.

## Configuration Objectives
- VLAN database:
  - HQ: `10 STAFF`, `20 IT`, `30 SERVER`, `99 MGMT`, `999 NATIVE_UNUSED`
  - Branch 1: `110`, `120`, `199`, `999`
  - Branch 2: `210`, `220`, `299`, `999`
- IEEE 802.1Q trunking with native VLAN `999` and explicit allowed VLAN lists
- LACP EtherChannel (`Port-channel1`, mode `active`) between `HQ-CORE-SW1` and `HQ-CORE-SW2` (`Et0/1`, `Et0/2`)
- Rapid-PVST+ with `HQ-CORE-SW1` as root primary and `HQ-CORE-SW2` as root secondary for VLANs `10,20,30,99`
- HSRP v2 on SVIs `Vlan10`, `Vlan20`, `Vlan30`, and `Vlan99` (`HQ-CORE-SW1` Active priority `110` preempt, `HQ-CORE-SW2` Standby priority `100` preempt)
- Router-on-a-Stick on `BR1-R1` (`Et0/2.110/120/199/999`) and `BR2-R1` (`Et0/2.210/220/299/999`)

## Verification Evidence (Actual Device Output)
- `verification/HQ-CORE-SW1-p2-verify.txt`: `Po1(SU) LACP Et0/1(P) Et0/2(P)`, Rapid-PVST+ root bridge for VLANs `10/20/30/99`, HSRP Active on VIP `.1`, ping `10.10.99.12` at 80% (first packet ARP miss).
- `verification/HQ-CORE-SW2-p2-verify.txt`: `Po1(SU) LACP`, HSRP Standby for VLANs `10/20/30/99`, Root Port `Po1`.
- Verification outputs for the remaining switches and routers are available under `verification/`, and running configurations under `configs/`.
