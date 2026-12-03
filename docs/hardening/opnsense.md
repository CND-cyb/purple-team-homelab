# OPNsense hardening log

Security measures applied to the firewall (opn01), with the date.

| Measure | Date |
| --- | --- | --- |
| System updated to the latest release | 2026-12-03 |
| Hardware offloading disabled (checksum, TSO, LRO), as recommended for virtual machines | 2026-12-03 |
| QEMU guest agent installed and enabled, so Proxmox can shut the VM down cleanly | 2026-12-03 |
| WAN blocks private networks: no device of the home network can open a connection to the lab | 2026-12-03 |
| Web interface only reachable from VLAN 10 (no access from the WAN) | 2026-12-03 |
| Root password reset, then replaced by a strong password stored in a password manager | 2026-12-03 |

## Pending

- Personal administrator account and two-factor authentication on the web interface.
- WireGuard remote access (step 5 of ADR 0001).
