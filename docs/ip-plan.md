# IP Addressing Plan (VLSM)

## 1. VLAN & LAN Subnets

### HQ (Bandung) - `10.10.0.0/16`

| VLAN ID | Nama | Subnet | Gateway (HSRP VIP) | `HQ-CORE-SW1` | `HQ-CORE-SW2` |
| --- | --- | --- | --- | --- | --- |
| 10 | STAFF | `10.10.10.0/24` | `10.10.10.1` | `10.10.10.2` | `10.10.10.3` |
| 20 | IT | `10.10.20.0/24` | `10.10.20.1` | `10.10.20.2` | `10.10.20.3` |
| 30 | SERVER | `10.10.30.0/24` | `10.10.30.1` | `10.10.30.2` | `10.10.30.3` |
| 99 | MGMT | `10.10.99.0/24` | `10.10.99.1` | `10.10.99.2` | `10.10.99.3` |
| 999 | NATIVE_UNUSED | - | - | - | - |

Management IP Access Switch HQ (VLAN 99):
- `HQ-ACC-SW1`: `10.10.99.11/24`
- `HQ-ACC-SW2`: `10.10.99.12/24`

Static Host Server HQ (VLAN 30):
- `HQ-SRV-APP`: `10.10.30.10/24`
- `HQ-SRV-MGMT`: `10.10.30.20/24`

### Branch 1 (Jakarta) - `10.20.0.0/16`

| VLAN ID | Nama | Subnet | Gateway (`BR1-R1`) | Keterangan |
| --- | --- | --- | --- | --- |
| 110 | BR1_STAFF | `10.20.10.0/24` | `10.20.10.1` | DHCP Pool |
| 120 | BR1_GUEST | `10.20.20.0/24` | `10.20.20.1` | DHCP Pool (isolated via ACL) |
| 199 | BR1_MGMT | `10.20.99.0/24` | `10.20.99.1` | `BR1-SW1`: `10.20.99.11/24` |

### Branch 2 (Surabaya) - `10.30.0.0/16`

| VLAN ID | Nama | Subnet | Gateway (`BR2-R1`) | Keterangan |
| --- | --- | --- | --- | --- |
| 210 | BR2_STAFF | `10.30.10.0/24` | `10.30.10.1` | DHCP Pool |
| 220 | BR2_GUEST | `10.30.20.0/24` | `10.30.20.1` | DHCP Pool (isolated via ACL) |
| 299 | BR2_MGMT | `10.30.99.0/24` | `10.30.99.1` | `BR2-SW1`: `10.30.99.11/24` |

## 2. Loopback Addresses

| Device | Interface | IP Address | Keterangan |
| --- | --- | --- | --- |
| `HQ-EDGE-R1` | `Loopback0` | `172.16.255.1/32` | Router-ID / Management |
| `HQ-CORE-SW1` | `Loopback0` | `172.16.255.2/32` | Router-ID / Management |
| `HQ-CORE-SW2` | `Loopback0` | `172.16.255.3/32` | Router-ID / Management |
| `BR1-R1` | `Loopback0` | `172.16.255.11/32` | Router-ID / Management |
| `BR2-R1` | `Loopback0` | `172.16.255.21/32` | Router-ID / Management |
| `ISP1-R1` | `Loopback0` | `203.0.113.1/32` | Public test target |
| `ISP2-R2` | `Loopback0` | `198.51.100.1/32` | Public test target |

## 3. Point-to-Point Links (`/30`)

### HQ Internal Routed Links

| Link | Subnet | Sisi A | Sisi B |
| --- | --- | --- | --- |
| `HQ-EDGE-R1` <-> `HQ-CORE-SW1` | `10.10.255.0/30` | `10.10.255.1` | `10.10.255.2` |
| `HQ-EDGE-R1` <-> `HQ-CORE-SW2` | `10.10.255.4/30` | `10.10.255.5` | `10.10.255.6` |

### WAN / ISP Links

| Link | Subnet | Sisi Enterprise | Sisi ISP |
| --- | --- | --- | --- |
| `HQ-EDGE-R1` <-> `ISP1-R1` | `203.0.113.4/30` | `203.0.113.5` | `203.0.113.6` |
| `HQ-EDGE-R1` <-> `ISP2-R2` | `198.51.100.4/30` | `198.51.100.5` | `198.51.100.6` |
| `BR1-R1` <-> `ISP1-R1` | `203.0.113.8/30` | `203.0.113.9` | `203.0.113.10` |
| `BR1-R1` <-> `ISP2-R2` | `198.51.100.8/30` | `198.51.100.9` | `198.51.100.10` |
| `BR2-R1` <-> `ISP1-R1` | `203.0.113.12/30` | `203.0.113.13` | `203.0.113.14` |
| `BR2-R1` <-> `ISP2-R2` | `198.51.100.12/30` | `198.51.100.13` | `198.51.100.14` |
| `ISP1-R1` <-> `ISP2-R2` | `192.0.2.0/30` | `192.0.2.1` (`ISP1`) | `192.0.2.2` (`ISP2`) |
