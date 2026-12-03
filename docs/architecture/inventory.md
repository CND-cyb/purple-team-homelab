# Inventory

Last updated: 2026-12-03

## Hosts

| Host | Hardware | OS / version | Role |
| --- | --- | --- | --- |
| pve01 | Mini-PC, Ryzen 7 5800U, 16 GB RAM, 500 GB disk | Proxmox VE 9.2.32, kernel 7.0.2-6-pve | Hypervisor |
| opn01 | VM on pve01, 2 vCPU, 4 GB RAM, 20 GB disk | OPNsense 26.7 | Firewall and router between the home network and the lab |

## Network interfaces (pve01)

| Interface | Type | Used by | Address | Notes |
| --- | --- | --- | --- | --- |
| nic0 | Ethernet | vmbr0 | — | Uplink to the home router |
| nic1 | Ethernet | vmbr1 | — | Break-glass port |
| wlp3s0 | Wi-Fi | — | — | Unused |
| vmbr0 | Linux bridge | Host, opn01 WAN | 192.168.1.250/24 | Temporary host management on the home network, see ADR 0001 |
| vmbr1 | Linux bridge | Host | 172.16.99.1/30 | Break-glass access, see runbook |
| vmbr2 | Linux bridge, VLAN aware | opn01 trunk | — | No physical port |
| vmbr2.10 | VLAN 10 on vmbr2 | Host | 10.10.10.2/24 | Administration VLAN, see ADR 0002 |

## Network interfaces (opn01)

| Interface | Proxmox bridge | Role | Address |
| --- | --- | --- | --- |
| vtnet0 | vmbr0 | WAN (home network) | 192.168.1.10/24, gateway 192.168.1.1 |
| vtnet1_vlan10 | vmbr2, VLAN 10 | LAN (administration) | 10.10.10.1/24 |
