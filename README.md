# Configuring NAT Overload (PAT) for Internet Connectivity

A **Cisco Packet Tracer** lab implementing **Port Address Translation (PAT / NAT Overload)** so an internal private LAN (`192.168.10.0/24`) can simultaneously access an external web server (`198.51.100.10`) through a single public IPv4 address (`209.165.200.226`).

---

## 1. Executive Summary & Lab Objectives
Because the ISP allocated only a single public IPv4 address (`209.165.200.226/30`) to edge router **R1**, all three internal workstations (**PC1–PC3**) could not be assigned public IPs individually. **NAT Overload (PAT)** solves this by translating private source addresses to the single public IP using unique TCP/UDP source ports.

**Core Objectives:**
- Establish Layer 2 and Layer 3 connectivity across the internal LAN (`192.168.10.0/24`), ISP transit link (`209.165.200.224/30`), and external web server network (`198.51.100.0/24`).
- Configure a static default route on **R1** pointing to ISP gateway **R2** (`209.165.200.225`).
- Implement **NAT Overload (PAT)** on **R1** using a standard ACL (`NAT_INSIDE_ACL`) mapped to outside interface `GigabitEthernet0/1`.
- Verify end-to-end HTTP/ICMP reachability from **PC1–PC3** to `198.51.100.10` and inspect active NAT translations on **R1**.

---

## 2. Network Topology & IPv4 Addressing Plan
Three internal PCs connect via an access switch to **R1**'s inside interface (`G0/0`). **R1** connects across a `/30` point-to-point WAN link to ISP Router **R2** (`G0/0`), which routes traffic to the public Web Server (`198.51.100.10/24`).

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **PC1** | NIC | `192.168.10.10` | `255.255.255.0` (`/24`) | `192.168.10.1` |
| **PC2** | NIC | `192.168.10.11` | `255.255.255.0` (`/24`) | `192.168.10.1` |
| **PC3** | NIC | `192.168.10.12` | `255.255.255.0` (`/24`) | `192.168.10.1` |
| **Router R1** | `G0/0` (Inside) | `192.168.10.1` | `255.255.255.0` (`/24`) | N/A |
| **Router R1** | `G0/1` (Outside) | `209.165.200.226` | `255.255.255.252` (`/30`) | N/A |
| **Router R2** | `G0/0` | `209.165.200.225` | `255.255.255.252` (`/30`) | N/A |
| **Router R2** | `G0/1` | `198.51.100.1` | `255.255.255.0` (`/24`) | N/A |
| **Web Server** | NIC | `198.51.100.10` | `255.255.255.0` (`/24`) | `198.51.100.1` |

<img width="470" height="264" alt="image" src="https://github.com/user-attachments/assets/52ce070a-4170-4a58-8f51-7a379bd0d8f3" />


---

## 3. Router & Host Configurations

### 3.1 Router R1 (Interfaces, Default Route & PAT)
**R1** acts as the NAT boundary device. `G0/0` is marked `ip nat inside` facing the private LAN, and `G0/1` is marked `ip nat outside` facing the ISP. The `overload` keyword enables PAT so multiple internal sessions share `209.165.200.226` simultaneously.

```cisco
enable
configure terminal
hostname Router R1

! Configure Inside LAN Interface
interface GigabitEthernet0/0/0
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown
 exit

! Configure Outside ISP Interface
interface GigabitEthernet0/1
 ip address 209.165.200.226 255.255.255.252
 ip nat outside
 no shutdown
 exit

! Configure Default Route toward ISP Router R2
ip route 0.0.0.0 0.0.0.0 209.165.200.225

! Define Internal Private Addresses Eligible for Translation
ip access-list standard NAT_INSIDE_ACL
 permit 192.168.10.0 0.0.0.255
 exit

! Enable NAT Overload (PAT) on Outside Interface
ip nat inside source list NAT_INSIDE_ACL interface GigabitEthernet0/1 overload

end
write memory
```
# PC1 IP Configuration
<img width="442" height="198" alt="image" src="https://github.com/user-attachments/assets/e67e51ca-f1ba-465f-9f11-648d6fd243c8" />

# Routing Verification 
<img width="475" height="273" alt="image" src="https://github.com/user-attachments/assets/689c3f19-f043-4a22-be80-908aa2cee1d3" />

# End-to-End Web Server Access
<img width="422" height="216" alt="image" src="https://github.com/user-attachments/assets/16236eca-6bb7-4206-9c7b-d051dc5e7ed2" />
<img width="470" height="182" alt="image" src="https://github.com/user-attachments/assets/5f87e0ad-a08d-46cc-8e03-1bbda54cc3b4" />

# Verifying NAT Overload Translation
<img width="470" height="95" alt="image" src="https://github.com/user-attachments/assets/aa7d8d7e-6a06-420b-ab37-65e0af79c863" />
<img width="413" height="102" alt="image" src="https://github.com/user-attachments/assets/da4ea057-137f-49f2-a10e-c0229b121751" />

# Conclusion and Key Takeaways 
This lab demonstrated how **NAT Overload (PAT)** enables an entire internal private subnet (`192.168.10.0/24`) to share a single public IPv4 address (`209.165.200.226`) without changing end-user addressing. In a real-world enterprise or SOC environment, PAT both conserves scarce public IPv4 space and adds a basic layer of internal host obfuscation by hiding private IP addresses behind the edge router.
