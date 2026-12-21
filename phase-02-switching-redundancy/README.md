# Phase 02 - Switching & Redundancy

Status: Selesai & terverifikasi di PNETLab.

## Target Konfigurasi
- VLAN database: HQ (`10 STAFF`, `20 IT`, `30 SERVER`, `99 MGMT`, `999 NATIVE_UNUSED`), BR1 (`110/120/199/999`), BR2 (`210/220/299/999`)
- Trunking IEEE 802.1Q dengan native VLAN `999` dan allowed VLAN list eksplisit
- LACP EtherChannel (`Port-channel1`, mode `active`) antara `HQ-CORE-SW1` dan `HQ-CORE-SW2` (`Et0/1`, `Et0/2`)
- Rapid-PVST+ dengan `HQ-CORE-SW1` sebagai root primary dan `HQ-CORE-SW2` sebagai root secondary untuk VLAN `10,20,30,99`
- HSRP v2 pada SVI `Vlan10`, `Vlan20`, `Vlan30`, `Vlan99` (`HQ-CORE-SW1` Active pri 110 preempt, `HQ-CORE-SW2` Standby pri 100 preempt)
- Router-on-a-Stick pada `BR1-R1` (`Et0/2.110/120/199/999`) dan `BR2-R1` (`Et0/2.210/220/299/999`)

## Bukti Verifikasi (Output Asli)
- `verification/HQ-CORE-SW1-p2-verify.txt`: `Po1(SU) LACP Et0/1(P) Et0/2(P)`, Rapid-PVST+ root bridge VLAN 10/20/30/99, HSRP Active pada VIP `.1`, ping `10.10.99.12` 80% (ARP miss paket pertama).
- `verification/HQ-CORE-SW2-p2-verify.txt`: `Po1(SU) LACP`, HSRP Standby untuk VLAN 10/20/30/99, Root Port `Po1`.
- Output verifikasi switch/router lain tersedia di direktori `verification/` dan running-config di `configs/`.
