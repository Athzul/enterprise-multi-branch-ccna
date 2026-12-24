# Phase 03 - Routing & WAN

Status: Selesai & terverifikasi di PNETLab.

## Target Konfigurasi
- ISP routing (`ISP1-R1` loopback `203.0.113.1/32`, `ISP2-R2` loopback `198.51.100.1/32`, peering `192.0.2.0/30`)
- Dual ISP default route dengan IP SLA + Track (`ip route 0.0.0.0 0.0.0.0 ... track 1`) dan floating static backup AD `10`
- GRE Tunnel redundan (Primary over ISP1 cost `100`, Backup over ISP2 cost `500`) antara `HQ-EDGE-R1` <-> `BR1-R1` (`Tunnel11/12`) dan `BR2-R1` (`Tunnel21/22`)
- OSPF Process 1 Area 0 pada seluruh device L3 internal dengan `passive-interface default`

## Bukti Verifikasi (Output Asli)
- `verification/HQ-EDGE-R1-p3-verify.txt`: 6/6 OSPF neighbor `FULL`, `Track 1` status `Up`, ping ke `10.20.10.1`, `10.30.10.1`, `203.0.113.1`, dan `198.51.100.1` 100% sukses, `traceroute 10.20.10.1` hop 1 via `172.16.11.2` (`Tunnel11`).
- `verification/failover-test-isp1-down.txt`: Saat `BR1-R1` `Ethernet0/0` (ISP1) di-shutdown, `Track 1` menjadi `Down`, default route pindah ke `198.51.100.10` (AD 10), dan `HQ-EDGE-R1` mengalihkan `10.20.10.0/24` ke `172.16.12.2` (`Tunnel12`, metric `510`).
- `verification/failover-test-isp1-restored.txt`: Setelah `Ethernet0/0` kembali up, seluruh 6 neighbor kembali `FULL` dan jalur kembali ke `Tunnel11` (metric `110`).
