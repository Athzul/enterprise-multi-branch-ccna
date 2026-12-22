# Phase 01 – Base Hardening

**Status:** Complete & verified in PNETLab (`11/11` Cisco IOL devices).

## Configuration Objectives
- Set hostnames, disable DNS lookup (`no ip domain-lookup`), configure domain `lab.local`
- Create local `admin` user (privilege 15 secret), `enable secret`, and `service password-encryption`
- Enable `service timestamps log/debug datetime msec localtime`
- Configure SSHv2 (non-exportable 2048-bit RSA keys), VTY `0 4` with `transport input ssh` and `login local`
- Configure login MOTD banner and console `logging synchronous`

## Verification Summary (Actual Device Output)
Full output is available in [verification/summary-ssh-and-version.txt](verification/summary-ssh-and-version.txt). Per-device running configurations are stored in `configs/`.

| Device | SSH Status | VTY Transport |
| :--- | :--- | :--- |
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

## Troubleshooting Note
Initially, running `crypto key generate rsa` without an explicit `modulus 2048` parameter failed to generate keys on several devices. Resolved by running `crypto key generate rsa general-keys modulus 2048`.
