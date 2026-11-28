# Sehat Clinic: Two-Building Network (Cisco Packet Tracer)

A two-building clinic network designed and implemented in Cisco Packet Tracer. It uses four VLANs, VLSM subnetting, router-on-a-stick inter-VLAN routing, DHCP on the routers, and static routing between the buildings.

## Scenario

Sehat Clinic is a private healthcare provider in Surabaya that is opening a second building across the street from its main clinic. The network engineer must connect both buildings and design the network.

**Requirements**

- a) One router and one switch in each building (all Cisco products).
- b) Four departments (Doctors, Pharmacy, Registration, Management), each in a different VLAN. The Doctors and Pharmacy VLANs are located in Building 2.
- c) Hosts obtain IPv4 addresses automatically.
- d) Both buildings must be able to communicate with each other.
- e) IP addresses must be allocated efficiently using VLSM.

The ISP provided the base network **172.16.10.0/24**.

## Topology

![Topology](images/01-topology.png)

| Building | Devices | VLANs |
|---|---|---|
| Building 1 (main clinic) | R1 (2911), SW1 (2960-24TT), 4 PCs | 30 Registration, 40 Management |
| Building 2 | R2 (2911), SW2 (2960-24TT), 4 PCs | 10 Doctors, 20 Pharmacy |

R1 and R2 are connected by a point-to-point link (172.16.10.72/30).

## IP plan (VLSM)

Host counts per department are assumptions (the scenario does not specify them).

| VLAN | Department | Hosts | Subnet | Gateway | Usable range |
|---|---|---|---|---|---|
| 10 | Doctors | 25 | 172.16.10.0/27 | 172.16.10.1 | .2 to .30 |
| 30 | Registration | 12 | 172.16.10.32/28 | 172.16.10.33 | .34 to .46 |
| 20 | Pharmacy | 10 | 172.16.10.48/28 | 172.16.10.49 | .50 to .62 |
| 40 | Management | 5 | 172.16.10.64/29 | 172.16.10.65 | .66 to .70 |
| - | R1-R2 link | 2 | 172.16.10.72/30 | R1 .73 / R2 .74 | - |

Addresses 172.16.10.76 to 172.16.10.255 are left free for future growth. The full plan, including interface and port assignments, is in [docs/ip-plan.md](docs/ip-plan.md).

## Design decisions

- **Router-on-a-stick:** each building's router routes between the VLANs of its own building through 802.1Q subinterfaces on Gi0/0.
- **DHCP on the routers:** R1 serves VLAN 30 and 40, R2 serves VLAN 10 and 20. Gateway addresses are excluded from the pools.
- **Static routes:** each router has routes to the two remote subnets. They cannot be summarized into one route because the Doctors and Pharmacy subnets are not contiguous.
- **VLSM:** subnets are allocated from largest to smallest, so no address space is wasted and a large block remains available.

## Verification

| Check | Evidence |
|---|---|
| VLANs and port assignment (SW1) | ![](images/02-show-vlan-brief-sw1.png) |
| VLANs and port assignment (SW2) | ![](images/03-show-vlan-brief-sw2.png) |
| Routing table (R1) | ![](images/04-show-ip-route-r1.png) |
| Routing table (R2) | ![](images/05-show-ip-route-r2.png) |
| DHCP bindings (R1) | ![](images/06-dhcp-binding-r1.png) |
| DHCP bindings (R2) | ![](images/07-dhcp-binding-r2.png) |
| Cross-building ping | ![](images/08-ping-cross-building.png) |

## Repository structure

```
.
├── README.md
├── Sehat-Clinic.pkt        # Packet Tracer file
├── docs/
│   └── ip-plan.md          # Full IP plan, interfaces, ports, routes
├── configs/
│   ├── R1.txt
│   ├── R2.txt
│   ├── SW1.txt
│   └── SW2.txt             # show running-config of each device
└── images/                 # Topology and verification screenshots
```

## How to open

1. Install Cisco Packet Tracer.
2. Open `Sehat-Clinic.pkt`.
3. All PCs are set to DHCP. Wait a few seconds for them to receive an address, then test with ping or the PDU tool. The first packet may fail because of ARP resolution; retry once.

## Skills demonstrated

VLAN creation and port assignment, 802.1Q trunking, router-on-a-stick, VLSM subnet design, DHCP server configuration, static routing, and verification with `show` commands.
