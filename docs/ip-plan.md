# IP Plan: Sehat Clinic

Base network from the ISP: **172.16.10.0/24**

## 1. Assumptions

The scenario does not state host counts, so the following were assumed. One address per subnet is reserved for the gateway.

| VLAN | Department | Hosts | Required (hosts + gateway) |
|---|---|---|---|
| 10 | Doctors | 25 | 26 |
| 20 | Pharmacy | 10 | 11 |
| 30 | Registration | 12 | 13 |
| 40 | Management | 5 | 6 |

## 2. VLSM allocation

Subnets are allocated from the largest requirement to the smallest.

| Subnet | Prefix | Mask | Network | First usable | Last usable | Broadcast | Gateway |
|---|---|---|---|---|---|---|---|
| Doctors (VLAN 10) | /27 | 255.255.255.224 | 172.16.10.0 | .1 | .30 | .31 | .1 |
| Registration (VLAN 30) | /28 | 255.255.255.240 | 172.16.10.32 | .33 | .46 | .47 | .33 |
| Pharmacy (VLAN 20) | /28 | 255.255.255.240 | 172.16.10.48 | .49 | .62 | .63 | .49 |
| Management (VLAN 40) | /29 | 255.255.255.248 | 172.16.10.64 | .65 | .70 | .71 | .65 |
| R1-R2 link | /30 | 255.255.255.252 | 172.16.10.72 | .73 | .74 | .75 | - |

Unused: 172.16.10.76 to 172.16.10.255 (reserved for growth).

## 3. VLANs

| VLAN ID | Name | Building | Switch |
|---|---|---|---|
| 10 | Doctors | 2 | SW2 |
| 20 | Pharmacy | 2 | SW2 |
| 30 | Registration | 1 | SW1 |
| 40 | Management | 1 | SW1 |

## 4. Router interfaces

| Device | Interface | VLAN | IP address | Description |
|---|---|---|---|---|
| R1 | Gi0/0 | - | none | Trunk to SW1 |
| R1 | Gi0/0.30 | 30 | 172.16.10.33/28 | Gateway Registration |
| R1 | Gi0/0.40 | 40 | 172.16.10.65/29 | Gateway Management |
| R1 | Gi0/1 | - | 172.16.10.73/30 | Link to R2 |
| R2 | Gi0/0 | - | none | Trunk to SW2 |
| R2 | Gi0/0.10 | 10 | 172.16.10.1/27 | Gateway Doctors |
| R2 | Gi0/0.20 | 20 | 172.16.10.49/28 | Gateway Pharmacy |
| R2 | Gi0/1 | - | 172.16.10.74/30 | Link to R1 |

## 5. Switch ports

| Switch | Port | Mode | VLAN | Connected to |
|---|---|---|---|---|
| SW1 | Fa0/1 to Fa0/2 | Access | 30 | PC-Reg1, PC-Reg2 |
| SW1 | Fa0/3 to Fa0/4 | Access | 40 | PC-Mgmt1, PC-Mgmt2 |
| SW1 | Fa0/24 | Trunk (30, 40) | - | R1 Gi0/0 |
| SW2 | Fa0/1 to Fa0/2 | Access | 10 | PC-Doc1, PC-Doc2 |
| SW2 | Fa0/3 to Fa0/4 | Access | 20 | PC-Pharm1, PC-Pharm2 |
| SW2 | Fa0/24 | Trunk (10, 20) | - | R2 Gi0/0 |

## 6. Static routes

| Router | Destination | Mask | Next hop |
|---|---|---|---|
| R1 | 172.16.10.0 (Doctors) | 255.255.255.224 | 172.16.10.74 |
| R1 | 172.16.10.48 (Pharmacy) | 255.255.255.240 | 172.16.10.74 |
| R2 | 172.16.10.32 (Registration) | 255.255.255.240 | 172.16.10.73 |
| R2 | 172.16.10.64 (Management) | 255.255.255.248 | 172.16.10.73 |

The two routes on each router cannot be merged because the remote subnets are not contiguous.

## 7. DHCP pools

| Router | Pool | Network | Default gateway | Excluded |
|---|---|---|---|---|
| R1 | REGISTRATION | 172.16.10.32/28 | 172.16.10.33 | 172.16.10.33 |
| R1 | MANAGEMENT | 172.16.10.64/29 | 172.16.10.65 | 172.16.10.65 |
| R2 | DOCTORS | 172.16.10.0/27 | 172.16.10.1 | 172.16.10.1 |
| R2 | PHARMACY | 172.16.10.48/28 | 172.16.10.49 | 172.16.10.49 |
