# Phase 01 - Base Hardening

Status: Selesai & terverifikasi di PNETLab.

## Target Konfigurasi
- Hostname, `no ip domain-lookup`, domain `lab.local`
- Local user `admin` (privilege 15 secret), `enable secret`, `service password-encryption`
- `service timestamps log/debug datetime msec localtime`
- SSHv2 (RSA 2048-bit non-exportable), VTY `0 4` `transport input ssh`, `login local`
- Login banner MOTD & console `logging synchronous`

## Ringkasan Verifikasi (Output Asli)
Ringkasan lengkap ada di [verification/summary-ssh-and-version.txt](verification/summary-ssh-and-version.txt). Running-config per device ada di `configs/`.

| Device | SSH Status | VTY Transport |
| --- | --- | --- |
| `ISP1-R1` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `ISP2-R2` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `HQ-EDGE-R1` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `HQ-CORE-SW1` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `HQ-CORE-SW2` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `HQ-ACC-SW1` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `HQ-ACC-SW2` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `BR1-R1` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `BR1-SW1` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `BR2-R1` | `SSH Enabled - version 2.0` | `transport input ssh` |
| `BR2-SW1` | `SSH Enabled - version 2.0` | `transport input ssh` |

## Catatan
Saat pertama kali dijalankan, `crypto key generate rsa` tanpa parameter `modulus 2048` sempat tidak menghasilkan key pada beberapa device. Diperbaiki menggunakan `crypto key generate rsa general-keys modulus 2048`. Detail tercatat di `docs/troubleshooting-log.md`.
