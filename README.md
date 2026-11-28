# Computer Networks Laboratory Programs

Comprehensive Cisco Packet Tracer simulations and network programming implementations for the Computer Networks Laboratory. This repository covers network layer routing protocols, switching and hub operations, dynamic host addressing, application services (DNS, Web, Telnet), packet lifetime (TTL) simulation, Address Resolution Protocol (ARP), VLAN topologies, wireless network configuration, and Part B network socket programming / algorithms.

## Student Details

| Field | Details |
| :--- | :--- |
| **Name** | Sharan S |
| **USN** | 1BM24CS264 |
| **Section** | 5J |

---

## Index of Programs

### Part A: Cisco Packet Tracer Simulations
| Program | Packet File | Output / Screenshot(s) | Description |
| :--- | :--- | :--- | :--- |
| **Lab 1** | [`1BM24CS264-CN-LAB1.pkt`](1BM24CS264-CN-LAB1.pkt) | [`1BM24CS264-CN-LAB1-output.png`](1BM24CS264-CN-LAB1-output.png) | Communication using a switch and a hub |
| **Lab 2** | [`1BM24CS264-CN-LAB2.pkt`](1BM24CS264-CN-LAB2.pkt) | [`1BM24CS264-CN-LAB2-output.png`](1BM24CS264-CN-LAB2-output.png) | Router interfaces and connectivity testing (Ping, Unreachable, Timed Out) |
| **Lab 3** | [`1BM24CS264-CN-LAB3.pkt`](1BM24CS264-CN-LAB3.pkt) | [`1BM24CS264-CN-LAB3-output.png`](1BM24CS264-CN-LAB3-output.png) | DHCP configuration within and outside a LAN |
| **Lab 4** | [`1BM24CS264-CN-LAB4.pkt`](1BM24CS264-CN-LAB4.pkt) | [`Topology`](1BM24CS264-CN-LAB4-topology.png) • [`CLI Ping`](1BM24CS264-CN-LAB4-cli-ping.png) | Static route and default route configuration |
| **Lab 5** | [`1BM24CS264-CN-LAB5.pkt`](1BM24CS264-CN-LAB5.pkt) | [`Servers`](1BM24CS264-CN-LAB5-servers.png) • [`Ping Test`](1BM24CS264-CN-LAB5-ping-test.png) • [`Web Browser`](1BM24CS264-CN-LAB5-web-browser.png) | Web Server (HTTP) and DNS Server configuration within a LAN |
| **Lab 6** | [`1BM24CS264-CN-LAB6.pkt`](1BM24CS264-CN-LAB6.pkt) | [`1BM24CS264-CN-LAB6-telnet.png`](1BM24CS264-CN-LAB6-telnet.png) | TELNET remote router access and administration |
| **Lab 7** | [`1BM24CS264-CN-LAB7.pkt`](1BM24CS264-CN-LAB7.pkt) | [`1BM24CS264-CN-LAB7-rip-route.png`](1BM24CS264-CN-LAB7-rip-route.png) | Dynamic routing using RIP (Routing Information Protocol) |
| **Lab 8** | [`1BM24CS264-CN-LAB8.pkt`](1BM24CS264-CN-LAB8.pkt) | [`Topology`](1BM24CS264-CN-LAB8-topology.png) • [`CLI`](1BM24CS264-CN-LAB8-ospf-cli.png) • [`Protocols`](1BM24CS264-CN-LAB8-protocols.png) | Dynamic routing using OSPF (Open Shortest Path First) |
| **Program 9** | *Demonstrated via Lab 7 & 8* | [`TTL Hops 1–5 (9 Screenshots)`](#hop-by-hop-simulation-screenshots) | Demonstration of Packet TTL (Time to Live) / Packet Lifetime |
| **Lab 10** | [`1BM24CS264-CN-LAB10.pkt`](1BM24CS264-CN-LAB10.pkt) | [`ARP Empty`](1BM24CS264-CN-LAB10-arp-empty.png) • [`ARP Resolved`](1BM24CS264-CN-LAB10-arp-resolved.png) | Address Resolution Protocol (ARP) operation and ARP table inspection |
| **Lab 11** | [`1BM24CS264-CN-LAB11.pkt`](1BM24CS264-CN-LAB11.pkt) | [`1BM24CS264-CN-LAB11-output.png`](1BM24CS264-CN-LAB11-output.png) | Multi-switch LAN / VLAN topology and connectivity verification |
| **Lab 12** | [`1BM24CS264-CN-LAB12.pkt`](1BM24CS264-CN-LAB12.pkt) | [`1BM24CS264-CN-LAB12-output.png`](1BM24CS264-CN-LAB12-output.png) | Wireless LAN (WLAN) configuration using Access Point / Wireless Router |

### Part B: Network Programming & Algorithms
| Program | Implementation File | Description |
| :--- | :--- | :--- |
| **Part B - 4** | [`1BM24CS264-CN-PartB_4.c`](1BM24CS264-CN-PartB_4.c) | Cyclic Redundancy Check (CRC-CCITT) error detection in C |
| **Part B - Suite** | [`Part_B_Lab_Programs.ipynb`](Part_B_Lab_Programs.ipynb) | Leaky Bucket congestion control, TCP Socket File Transfer, UDP Socket File Transfer |

---

## Detailed Lab Programs & Visual Proofs

### Lab 1: Communication Using a Switch and a Hub
- **Packet File**: [`1BM24CS264-CN-LAB1.pkt`](1BM24CS264-CN-LAB1.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB1-output.png`](1BM24CS264-CN-LAB1-output.png)
- **Objective**: Create a network topology and simulate sending simple PDUs from source to destination using both a hub and a switch as connecting devices; demonstrate ICMP ping messages.
- **Expected Observation**: Devices connected to the switch forward frames selectively based on MAC address learning, while the hub broadcasts incoming frames to all ports. End devices communicate successfully within their respective LAN segments.

#### Screenshot:
![Lab 1 Output](1BM24CS264-CN-LAB1-output.png)

---

### Lab 2: Router Interfaces and Connectivity Testing
- **Packet File**: [`1BM24CS264-CN-LAB2.pkt`](1BM24CS264-CN-LAB2.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB2-output.png`](1BM24CS264-CN-LAB2-output.png)
- **Objective**: Configure IP addresses on router interfaces (FastEthernet 0/0 and 0/1) and explore ICMP diagnostic messages: *ping replies*, *destination host unreachable*, *request timed out*.
- **Expected Observation**: Valid direct links yield prompt replies; unconfigured routes generate `Destination host unreachable`, while inactive links result in `Request timed out`.

#### Screenshot:
![Lab 2 Output](1BM24CS264-CN-LAB2-output.png)

---

### Lab 3: DHCP Configuration Within and Outside a LAN
- **Packet File**: [`1BM24CS264-CN-LAB3.pkt`](1BM24CS264-CN-LAB3.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB3-output.png`](1BM24CS264-CN-LAB3-output.png)
- **Objective**: Configure a centralized DHCP server to distribute dynamic IP addresses, default gateways, and DNS settings to clients within the local LAN and to remote LANs via a router DHCP relay agent (`ip helper-address`).
- **Expected Observation**: Host PCs receive IP addresses automatically from their designated IP pools (`10.0.0.x` and `20.0.0.x`), and inter-LAN communication succeeds.

#### Screenshot:
![Lab 3 Output](1BM24CS264-CN-LAB3-output.png)

---

### Lab 4: Static and Default Routing
- **Packet File**: [`1BM24CS264-CN-LAB4.pkt`](1BM24CS264-CN-LAB4.pkt)
- **Screenshots**: [`Topology`](1BM24CS264-CN-LAB4-topology.png) • [`CLI Ping`](1BM24CS264-CN-LAB4-cli-ping.png)
- **Objective**: Configure static routes (`ip route <destination-network> <subnet-mask> <next-hop>`) on the central router and default static routes (`0.0.0.0 0.0.0.0`) on edge routers.
- **Expected Observation**: Routing tables display static (`S`) and static default (`S*`) entries. End-to-end ping between remote subnets (`10.0.0.10` and `40.0.0.10`) completes with full reply packets.

#### Screenshots:
**Topology & PDU Simulation:**
![Lab 4 Topology](1BM24CS264-CN-LAB4-topology.png)

**CLI Ping Verification:**
![Lab 4 CLI Ping](1BM24CS264-CN-LAB4-cli-ping.png)

---

### Lab 5: Web Server and DNS Configuration Within a LAN
- **Packet File**: [`1BM24CS264-CN-LAB5.pkt`](1BM24CS264-CN-LAB5.pkt)
- **Screenshots**: [`Servers`](1BM24CS264-CN-LAB5-servers.png) • [`Ping Test`](1BM24CS264-CN-LAB5-ping-test.png) • [`Web Browser`](1BM24CS264-CN-LAB5-web-browser.png)
- **Objective**: Configure HTTP Web Server services and DNS Server records (A Record: `www.mysite.com` -> `10.0.0.20`) inside a local area network.
- **Expected Observation**: Client PC resolves the domain name via DNS ping queries and renders the hosted webpage (`Welcome to My Website`) in the Cisco Packet Tracer web browser.

#### Screenshots:
**Server Configurations & Topology:**
![Lab 5 Servers](1BM24CS264-CN-LAB5-servers.png)

**Command Prompt DNS Ping Test:**
![Lab 5 Ping Test](1BM24CS264-CN-LAB5-ping-test.png)

**Web Browser Domain Verification:**
![Lab 5 Web Browser](1BM24CS264-CN-LAB5-web-browser.png)

---

### Lab 6: TELNET Remote Access to Router
- **Packet File**: [`1BM24CS264-CN-LAB6.pkt`](1BM24CS264-CN-LAB6.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB6-telnet.png`](1BM24CS264-CN-LAB6-telnet.png)
- **Objective**: Configure Virtual Terminal (VTY) lines `0 4` on a router with password authentication, MD5-encrypted `enable secret`, and access the router remotely from an administrator PC via Telnet.
- **Expected Observation**: Successful login authentication through `telnet 10.0.0.1`, verification of active sessions with `show users`, and router interface inspection via `show ip interface brief`.

#### Screenshot:
![Lab 6 Telnet Session](1BM24CS264-CN-LAB6-telnet.png)

---

### Lab 7: Dynamic Routing Using RIP (Routing Information Protocol)
- **Packet File**: [`1BM24CS264-CN-LAB7.pkt`](1BM24CS264-CN-LAB7.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB7-rip-route.png`](1BM24CS264-CN-LAB7-rip-route.png)
- **Objective**: Configure RIP dynamic distance-vector routing on a 3-router network topology. Advertise connected classful networks under `router rip`.
- **Expected Observation**: Routers exchange routing tables periodically (every 30 seconds). `show ip route` shows dynamically learned `R` routes with Administrative Distance 120 and hop counts. End-to-end ping between hosts across all three routers is verified.

#### Screenshot:
![Lab 7 RIP Routing](1BM24CS264-CN-LAB7-rip-route.png)

---

### Lab 8: Dynamic Routing Using OSPF (Open Shortest Path First)
- **Packet File**: [`1BM24CS264-CN-LAB8.pkt`](1BM24CS264-CN-LAB8.pkt)
- **Screenshots**: [`Topology`](1BM24CS264-CN-LAB8-topology.png) • [`CLI`](1BM24CS264-CN-LAB8-ospf-cli.png) • [`Protocols`](1BM24CS264-CN-LAB8-protocols.png)
- **Objective**: Configure OSPF link-state routing using process IDs, inverse wildcard masks, and backbone Area 0 (`network <net-ip> <wildcard> area 0`).
- **Expected Observation**: Routers establish OSPF adjacency, populate link-state databases, and populate routing tables with `O` entries (Administrative Distance 110). Verified using `show ip route ospf` and `show ip protocols`.

#### Screenshots:
**OSPF Network Topology:**
![Lab 8 Topology](1BM24CS264-CN-LAB8-topology.png)

**CLI OSPF Configuration:**
![Lab 8 OSPF CLI](1BM24CS264-CN-LAB8-ospf-cli.png)

**OSPF Protocol Details & Route Verification:**
![Lab 8 Protocols](1BM24CS264-CN-LAB8-protocols.png)

---

### Program 9: Demonstration of Packet TTL (Time to Live) / Packet Lifetime
- **Implementation**: Performed directly on the multi-router topologies configured in **Lab 7 (RIP)** and **Lab 8 (OSPF)** using Cisco Packet Tracer **Simulation Mode**. A separate `.pkt` file is not required as it directly demonstrates packet lifetime across these multi-hop routing paths.
- **Objective**: Observe that as an IP packet crosses each intermediary router hop, the router decrements the IP header **TTL (Time to Live)** field by exactly 1 before forwarding, preventing infinite routing loops.
- **Observed TTL Progression**:
  1. **Hop 1 (PC0 Outbound)**: Initial packet generated with `TTL = 255`.
  2. **Hop 2 (Router 1)**: Inbound PDU has `TTL = 255`; forwarded outbound PDU decrements to `TTL = 254`.
  3. **Hop 3 (Router 2)**: Inbound PDU has `TTL = 254`; forwarded outbound PDU decrements to `TTL = 253`.
  4. **Hop 4 (PC1 Inbound)**: Destination PC1 receives the packet with `TTL = 252`.
  5. **Return Reply (PC1 to PC0)**: PC1 generates an ICMP Echo Reply with fresh initial TTL, traversed back through the routers with corresponding hop decrements.

#### Hop-by-Hop Simulation Screenshots:

| Hop / Step | Inbound PDU (Received) | Outbound PDU (Forwarded) |
| :--- | :---: | :---: |
| **Hop 1: PC0 (Source)** | *Originating Node* | ![PC0 Outbound TTL 255](1BM24CS264-CN-PRG9-TTL-hop1-PC0-outbound.png) |
| **Hop 2: Router 1** | ![Router 1 Inbound TTL 255](1BM24CS264-CN-PRG9-TTL-hop2-R1-inbound.png) | ![Router 1 Outbound TTL 254](1BM24CS264-CN-PRG9-TTL-hop2-R1-outbound.png) |
| **Hop 3: Router 2** | ![Router 2 Inbound TTL 254](1BM24CS264-CN-PRG9-TTL-hop3-R2-inbound.png) | ![Router 2 Outbound TTL 253](1BM24CS264-CN-PRG9-TTL-hop3-R2-outbound.png) |
| **Hop 4: PC1 (Destination)** | ![PC1 Inbound TTL 252](1BM24CS264-CN-PRG9-TTL-hop4-PC1-inbound.png) | ![PC1 Reply Generation](1BM24CS264-CN-PRG9-TTL-hop4-PC1-reply.png) |
| **Return Path: Router 0** | ![Return Router Inbound](1BM24CS264-CN-PRG9-TTL-hop5-R0-inbound.png) | ![Return Router Outbound](1BM24CS264-CN-PRG9-TTL-hop5-R0-outbound.png) |

---

### Lab 10: Address Resolution Protocol (ARP)
- **Packet File**: [`1BM24CS264-CN-LAB10.pkt`](1BM24CS264-CN-LAB10.pkt)
- **Screenshots**: [`ARP Empty`](1BM24CS264-CN-LAB10-arp-empty.png) • [`ARP Resolved`](1BM24CS264-CN-LAB10-arp-resolved.png)
- **Objective**: Construct a local area network to understand the concept and operation of ARP (mapping 32-bit IP addresses to 48-bit MAC hardware addresses).
- **Procedure**:
  1. Inspect the host ARP cache initially using `arp -a` or the Packet Tracer magnifier tool to verify that the table is completely empty.
  2. Send an ICMP PDU across hosts. Notice an ARP broadcast request (`Who has IP X? Tell IP Y`) and unicast reply (`IP X is at MAC Z`).
  3. Re-inspect the ARP table to observe the newly resolved physical hardware addresses.

#### Screenshots:
**Initial Empty ARP Table:**
![ARP Table Empty](1BM24CS264-CN-LAB10-arp-empty.png)

**Resolved ARP Table (IP & MAC Address Bindings):**
![ARP Table Resolved](1BM24CS264-CN-LAB10-arp-resolved.png)

---

### Lab 11: Multi-Switch LAN / VLAN Topology
- **Packet File**: [`1BM24CS264-CN-LAB11.pkt`](1BM24CS264-CN-LAB11.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB11-output.png`](1BM24CS264-CN-LAB11-output.png)
- **Objective**: Configure an enterprise multi-switch topology interconnecting multiple department hosts (PC0 to PC3). Verify broadcast domain separation and packet transmission.
- **Expected Observation**: Switching tables forward unicast packets efficiently between designated endpoints, and ICMP connectivity tests pass with 0% packet loss.

#### Screenshot:
![Lab 11 Output](1BM24CS264-CN-LAB11-output.png)

---

### Lab 12: Wireless LAN (WLAN) Configuration
- **Packet File**: [`1BM24CS264-CN-LAB12.pkt`](1BM24CS264-CN-LAB12.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB12-output.png`](1BM24CS264-CN-LAB12-output.png)
- **Objective**: Configure a Wireless LAN (WLAN) network integrating a Linksys WRT300N Wireless Router, edge switch, fixed PC, and wireless laptops equipped with wireless NICs (WPC300N).
- **Expected Observation**: Wireless clients associate over radio frequencies (SSID / wireless channel), obtain dynamic DHCP IP configurations, and successfully exchange packets across both wired and wireless infrastructure.

#### Screenshot:
![Lab 12 Output](1BM24CS264-CN-LAB12-output.png)

---

### Part B - Program 4: Cyclic Redundancy Check (CRC-CCITT) Error Detection
- **Source Code**: [`1BM24CS264-CN-PartB_4.c`](1BM24CS264-CN-PartB_4.c)
- **Objective**: Implement error detection using the Cyclic Redundancy Check (CRC) polynomial code in C (using CRC-CCITT or custom generator polynomial).
- **Algorithm**:
  1. Given a binary data word of length $k$ and a generator polynomial of length $n$.
  2. Append $(n - 1)$ zeros to the data word.
  3. Perform modulo-2 binary division (using bitwise XOR operations) between the appended message and the generator.
  4. The remainder from division constitutes the CRC checksum.
  5. Append the checksum to the original message to form the transmitted codeword.
  6. At the receiver, divide the incoming message by the generator polynomial. A zero remainder confirms error-free transmission; a non-zero remainder signals transmission corruption.

#### How to Compile and Run:
```bash
gcc -o crc 1BM24CS264-CN-PartB_4.c
./crc
```

#### Sample Interaction:
```text
Enter the generation polynomial:
10001000000100001
Generator polynomial is CRC-CCITT: 10001000000100001
Enter the message:
1101011011

Message polynomial appended with zeros:
11010110110000000000000000
Checksum (remainder):
1011001011010110

Message with checksum appended:
11010110111011001011010110

Enter the received message:
11010110111011001011010110
Received polynomial is error-free
```

---

### Part B - Programs Suite (Jupyter Notebook)
- **File**: [`Part_B_Lab_Programs.ipynb`](Part_B_Lab_Programs.ipynb)
- **Contents**:
  1. **Leaky Bucket Traffic Shaping Algorithm**: Simulates packet arrival, queue buffer constraints, constant-rate packet departure, and packet drop tracking.
  2. **TCP Socket File Transfer**: Client-server socket communication over TCP stream sockets for requesting and transferring text files.
  3. **UDP Socket File Transfer**: Datagram-based socket communication over UDP for requesting and transmitting file content without connection overhead.

---

## How to Run the Simulations

1. **Prerequisites**: Install **Cisco Packet Tracer** (v8.x recommended) and **GCC** (for C programs).
2. **Open Topology**: Double-click any `.pkt` file or open it via **File → Open** in Cisco Packet Tracer.
3. **Verify Links**: Ensure interface status lights transition from red/amber to green (spanning tree & link-up converged).
4. **Interactive Tests**:
   - Open any host PC, navigate to **Desktop → Command Prompt**, and issue `ping <target-ip>`.
   - For web services (Lab 5), open **Desktop → Web Browser** and enter `http://www.mysite.com`.
   - For remote management (Lab 6), open **Command Prompt** and enter `telnet 10.0.0.1`.
5. **Simulation Mode Inspection (TTL / PDU Life)**:
   - Click the **Simulation Mode** icon (bottom-right or `Shift + S`).
   - Create a Simple PDU (shortcut `P`) and select source and destination.
   - Click **Capture / Forward** step-by-step and click the animated packet envelope on any link or router to inspect Layer 2/3 headers and verify the TTL decrement.

---

## Learning Outcomes

- Differentiate Layer 1 (Hub) and Layer 2 (Switch) frame handling and collision/broadcast domain boundaries.
- Configure router interfaces, static routing tables, and default fallback routes (`0.0.0.0/0`).
- Deploy dynamic host addressing via DHCP Server and router DHCP relay agents (`ip helper-address`).
- Host and access application layer protocols (DNS name resolution, HTTP web servers, Telnet remote CLI).
- Configure and evaluate Interior Gateway dynamic routing protocols: Distance-Vector (RIP) vs. Link-State (OSPF).
- Analyze packet lifetimes and verify hop-by-hop Time To Live (TTL) decrementation across routed networks.
- Understand Address Resolution Protocol (ARP) mechanics for IP-to-MAC resolution.
- Deploy unified wired and wireless networks using wireless access points and client laptop NICs.
- Programmatically implement modulo-2 polynomial division for CRC error detection in data communication.
- Implement traffic shaping (Leaky Bucket) and network socket communication (TCP/UDP) in Python.
