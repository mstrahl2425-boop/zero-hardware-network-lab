# Zero-Hardware Virtual Corporate Network Lab

## 📌 Project Overview
This project is a fully functional corporate network that runs entirely inside a computer without physical hardware. It uses **VirtualBox** for virtualization and **Ansible** to automatically configure everything using code.

## 🗺️ Network Diagram
```text
     ┌──────────────────────────────────────────────────┐
     │           Ubuntu Management Machine              │
     │               (IP: 192.168.56.10)                │
     └───────────────────────┬──────────────────────────┘
                             │ (Configures via SSH)
                             ▼
     ┌──────────────────────────────────────────────────┐
     │             VyOS Virtual Router                  │
     │           (Management IP: 192.168.56.20)         │
     └───────┬───────────────┼───────────────┬──────────┘
             │               │               │
             ▼               ▼               ▼
       [VLAN 10: MGMT] [VLAN 20: DMZ]  [VLAN 30: CORP]
```

## 🛠️ Network Subnets
* **VLAN 10 (Management)**: 192.168.10.1 — Used for managing network devices.
* **VLAN 20 (DMZ / Public)**: 192.168.20.1 — For public-facing web servers.
* **VLAN 30 (Corporate)**: 192.168.30.1 — For employee computers.
