# Computer Networks Laboratory (All Programs 1 to 16)

Comprehensive Cisco Packet Tracer simulations (Cycle 1: Programs 1 to 12) and network socket programming / algorithm implementations (Cycle 2: Programs 13 to 16) for the Computer Networks Laboratory course at B.M.S. College of Engineering.

## Student Details

| Field | Details |
| :--- | :--- |
| **Name** | Sharan S |
| **USN** | 1BM24CS264 |
| **Section** | 5J |
| **Institution** | B.M.S. College of Engineering, Bengaluru |

---

## Index of All 16 Programs

### Cycle 1: Cisco Packet Tracer Simulations (Programs 1 – 12)
| Program | Packet File | Output / Screenshot(s) | Description |
| :--- | :--- | :--- | :--- |
| **Program 1** | [`1BM24CS264-CN-LAB1.pkt`](1BM24CS264-CN-LAB1.pkt) | [`1BM24CS264-CN-LAB1-output.png`](1BM24CS264-CN-LAB1-output.png) | Communication using a switch and a hub |
| **Program 2** | [`1BM24CS264-CN-LAB2.pkt`](1BM24CS264-CN-LAB2.pkt) | [`1BM24CS264-CN-LAB2-output.png`](1BM24CS264-CN-LAB2-output.png) | Router interfaces and connectivity testing (Ping, Unreachable, Timed Out) |
| **Program 3** | [`1BM24CS264-CN-LAB3.pkt`](1BM24CS264-CN-LAB3.pkt) | [`1BM24CS264-CN-LAB3-output.png`](1BM24CS264-CN-LAB3-output.png) | DHCP configuration within and outside a LAN |
| **Program 4** | [`1BM24CS264-CN-LAB4.pkt`](1BM24CS264-CN-LAB4.pkt) | [`Topology`](1BM24CS264-CN-LAB4-topology.png) • [`CLI Ping`](1BM24CS264-CN-LAB4-cli-ping.png) | Static route and default route configuration |
| **Program 5** | [`1BM24CS264-CN-LAB5.pkt`](1BM24CS264-CN-LAB5.pkt) | [`Servers`](1BM24CS264-CN-LAB5-servers.png) • [`Ping Test`](1BM24CS264-CN-LAB5-ping-test.png) • [`Web Browser`](1BM24CS264-CN-LAB5-web-browser.png) | Web Server (HTTP) and DNS Server configuration within a LAN |
| **Program 6** | [`1BM24CS264-CN-LAB6.pkt`](1BM24CS264-CN-LAB6.pkt) | [`1BM24CS264-CN-LAB6-telnet.png`](1BM24CS264-CN-LAB6-telnet.png) | TELNET remote router access and administration |
| **Program 7** | [`1BM24CS264-CN-LAB7.pkt`](1BM24CS264-CN-LAB7.pkt) | [`1BM24CS264-CN-LAB7-rip-route.png`](1BM24CS264-CN-LAB7-rip-route.png) | Dynamic routing using RIP (Routing Information Protocol) |
| **Program 8** | [`1BM24CS264-CN-LAB8.pkt`](1BM24CS264-CN-LAB8.pkt) | [`Topology`](1BM24CS264-CN-LAB8-topology.png) • [`CLI`](1BM24CS264-CN-LAB8-ospf-cli.png) • [`Protocols`](1BM24CS264-CN-LAB8-protocols.png) | Dynamic routing using OSPF (Open Shortest Path First) |
| **Program 9** | *Demonstrated via Lab 7 & 8* | [`TTL Hops 1–5 (9 Screenshots)`](#program-9-demonstration-of-packet-ttl-time-to-live--packet-lifetime) | Demonstration of Packet TTL (Time to Live) / Packet Lifetime |
| **Program 10** | [`1BM24CS264-CN-LAB10.pkt`](1BM24CS264-CN-LAB10.pkt) | [`ARP Empty`](1BM24CS264-CN-LAB10-arp-empty.png) • [`ARP Resolved`](1BM24CS264-CN-LAB10-arp-resolved.png) | Address Resolution Protocol (ARP) operation and ARP table inspection |
| **Program 11** | [`1BM24CS264-CN-LAB11.pkt`](1BM24CS264-CN-LAB11.pkt) | [`1BM24CS264-CN-LAB11-output.png`](1BM24CS264-CN-LAB11-output.png) | Multi-switch LAN / VLAN topology and connectivity verification |
| **Program 12** | [`1BM24CS264-CN-LAB12.pkt`](1BM24CS264-CN-LAB12.pkt) | [`1BM24CS264-CN-LAB12-output.png`](1BM24CS264-CN-LAB12-output.png) | Wireless LAN (WLAN) configuration using Access Point / Wireless Router |

### Cycle 2: Network Programming & Algorithms (Programs 13 – 16)
| Program | Implementation File | Output / Screenshot | Description |
| :--- | :--- | :--- | :--- |
| **Program 13** | [`1BM24CS264-CN-PRG13-LeakyBucket.py`](1BM24CS264-CN-PRG13-LeakyBucket.py) | [`1BM24CS264-CN-PRG13-output.png`](1BM24CS264-CN-PRG13-output.png) | Leaky Bucket congestion control / traffic shaping algorithm in Python |
| **Program 14** | [`1BM24CS264-CN-PRG14-TCP-FileTransfer.py`](1BM24CS264-CN-PRG14-TCP-FileTransfer.py) | [`1BM24CS264-CN-PRG14-output.png`](1BM24CS264-CN-PRG14-output.png) | Client-Server file transfer program using TCP stream sockets |
| **Program 15** | [`1BM24CS264-CN-PRG15-UDP-FileTransfer.py`](1BM24CS264-CN-PRG15-UDP-FileTransfer.py) | [`1BM24CS264-CN-PRG15-output.png`](1BM24CS264-CN-PRG15-output.png) | Client-Server file transfer program using UDP datagram sockets |
| **Program 16** | [`1BM24CS264-CN-PRG16-CRC.c`](1BM24CS264-CN-PRG16-CRC.c) | [`1BM24CS264-CN-PRG16-output.png`](1BM24CS264-CN-PRG16-output.png) | Cyclic Redundancy Check (CRC-CCITT) error detection in C |

*Note: The Jupyter Notebook [`Part_B_Lab_Programs.ipynb`](Part_B_Lab_Programs.ipynb) contains interactive test suites for Programs 13, 14, and 15.*

---

## Detailed Lab Programs & Visual Proofs

### Program 1: Communication Using a Switch and a Hub
- **Packet File**: [`1BM24CS264-CN-LAB1.pkt`](1BM24CS264-CN-LAB1.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB1-output.png`](1BM24CS264-CN-LAB1-output.png)
- **Objective**: Create a network topology and simulate sending simple PDUs from source to destination using both a hub and a switch as connecting devices; demonstrate ICMP ping messages.
- **Expected Observation**: Devices connected to the switch forward frames selectively based on MAC address learning, while the hub broadcasts incoming frames to all ports. End devices communicate successfully within their respective LAN segments.

#### Screenshot:
![Program 1 Output](1BM24CS264-CN-LAB1-output.png)

---

### Program 2: Router Interfaces and Connectivity Testing
- **Packet File**: [`1BM24CS264-CN-LAB2.pkt`](1BM24CS264-CN-LAB2.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB2-output.png`](1BM24CS264-CN-LAB2-output.png)
- **Objective**: Configure IP addresses on router interfaces (FastEthernet 0/0 and 0/1) and explore ICMP diagnostic messages: *ping replies*, *destination host unreachable*, *request timed out*.
- **Expected Observation**: Valid direct links yield prompt replies; unconfigured routes generate `Destination host unreachable`, while inactive links result in `Request timed out`.

#### Screenshot:
![Program 2 Output](1BM24CS264-CN-LAB2-output.png)

---

### Program 3: DHCP Configuration Within and Outside a LAN
- **Packet File**: [`1BM24CS264-CN-LAB3.pkt`](1BM24CS264-CN-LAB3.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB3-output.png`](1BM24CS264-CN-LAB3-output.png)
- **Objective**: Configure a centralized DHCP server to distribute dynamic IP addresses, default gateways, and DNS settings to clients within the local LAN and to remote LANs via a router DHCP relay agent (`ip helper-address`).
- **Expected Observation**: Host PCs receive IP addresses automatically from their designated IP pools (`10.0.0.x` and `20.0.0.x`), and inter-LAN communication succeeds.

#### Screenshot:
![Program 3 Output](1BM24CS264-CN-LAB3-output.png)

---

### Program 4: Static and Default Routing
- **Packet File**: [`1BM24CS264-CN-LAB4.pkt`](1BM24CS264-CN-LAB4.pkt)
- **Screenshots**: [`Topology`](1BM24CS264-CN-LAB4-topology.png) • [`CLI Ping`](1BM24CS264-CN-LAB4-cli-ping.png)
- **Objective**: Configure static routes (`ip route <destination-network> <subnet-mask> <next-hop>`) on the central router and default static routes (`0.0.0.0 0.0.0.0`) on edge routers.
- **Expected Observation**: Routing tables display static (`S`) and static default (`S*`) entries. End-to-end ping between remote subnets completes with full reply packets.

#### Screenshots:
**Topology & PDU Simulation:**
![Program 4 Topology](1BM24CS264-CN-LAB4-topology.png)

**CLI Ping Verification:**
![Program 4 CLI Ping](1BM24CS264-CN-LAB4-cli-ping.png)

---

### Program 5: Web Server and DNS Configuration Within a LAN
- **Packet File**: [`1BM24CS264-CN-LAB5.pkt`](1BM24CS264-CN-LAB5.pkt)
- **Screenshots**: [`Servers`](1BM24CS264-CN-LAB5-servers.png) • [`Ping Test`](1BM24CS264-CN-LAB5-ping-test.png) • [`Web Browser`](1BM24CS264-CN-LAB5-web-browser.png)
- **Objective**: Configure HTTP Web Server services and DNS Server records (A Record: `www.mysite.com` -> `10.0.0.20`) inside a local area network.
- **Expected Observation**: Client PC resolves the domain name via DNS queries and renders the hosted webpage (`Welcome to My Website`) in the Cisco Packet Tracer web browser.

#### Screenshots:
**Server Configurations & Topology:**
![Program 5 Servers](1BM24CS264-CN-LAB5-servers.png)

**Command Prompt DNS Ping Test:**
![Program 5 Ping Test](1BM24CS264-CN-LAB5-ping-test.png)

**Web Browser Domain Verification:**
![Program 5 Web Browser](1BM24CS264-CN-LAB5-web-browser.png)

---

### Program 6: TELNET Remote Access to Router
- **Packet File**: [`1BM24CS264-CN-LAB6.pkt`](1BM24CS264-CN-LAB6.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB6-telnet.png`](1BM24CS264-CN-LAB6-telnet.png)
- **Objective**: Configure Virtual Terminal (VTY) lines `0 4` on a router with password authentication, MD5-encrypted `enable secret`, and access the router remotely from an administrator PC via Telnet.
- **Expected Observation**: Successful login authentication through `telnet 10.0.0.1`, verification of active sessions with `show users`, and router interface inspection via `show ip interface brief`.

#### Screenshot:
![Program 6 Telnet Session](1BM24CS264-CN-LAB6-telnet.png)

---

### Program 7: Dynamic Routing Using RIP (Routing Information Protocol)
- **Packet File**: [`1BM24CS264-CN-LAB7.pkt`](1BM24CS264-CN-LAB7.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB7-rip-route.png`](1BM24CS264-CN-LAB7-rip-route.png)
- **Objective**: Configure RIP dynamic distance-vector routing on a 3-router network topology. Advertise connected classful networks under `router rip`.
- **Expected Observation**: Routers exchange routing tables periodically (every 30 seconds). `show ip route` shows dynamically learned `R` routes with Administrative Distance 120 and hop counts. End-to-end ping between hosts across all three routers is verified.

#### Screenshot:
![Program 7 RIP Routing](1BM24CS264-CN-LAB7-rip-route.png)

---

### Program 8: Dynamic Routing Using OSPF (Open Shortest Path First)
- **Packet File**: [`1BM24CS264-CN-LAB8.pkt`](1BM24CS264-CN-LAB8.pkt)
- **Screenshots**: [`Topology`](1BM24CS264-CN-LAB8-topology.png) • [`CLI`](1BM24CS264-CN-LAB8-ospf-cli.png) • [`Protocols`](1BM24CS264-CN-LAB8-protocols.png)
- **Objective**: Configure OSPF link-state routing using process IDs, inverse wildcard masks, and backbone Area 0 (`network <net-ip> <wildcard> area 0`).
- **Expected Observation**: Routers establish OSPF adjacency, populate link-state databases, and build routing tables with `O` entries (Administrative Distance 110). Verified using `show ip route ospf` and `show ip protocols`.

#### Screenshots:
**OSPF Network Topology:**
![Program 8 Topology](1BM24CS264-CN-LAB8-topology.png)

**CLI OSPF Configuration:**
![Program 8 OSPF CLI](1BM24CS264-CN-LAB8-ospf-cli.png)

**OSPF Protocol Details & Route Verification:**
![Program 8 Protocols](1BM24CS264-CN-LAB8-protocols.png)

---

### Program 9: Demonstration of Packet TTL (Time to Live) / Packet Lifetime
- **Implementation**: Performed directly on the multi-router topologies configured in **Program 7 (RIP)** and **Program 8 (OSPF)** using Cisco Packet Tracer **Simulation Mode**. A separate `.pkt` file is not required as it directly demonstrates packet lifetime across these multi-hop routing paths.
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

### Program 10: Address Resolution Protocol (ARP)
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

### Program 11: Multi-Switch LAN / VLAN Topology
- **Packet File**: [`1BM24CS264-CN-LAB11.pkt`](1BM24CS264-CN-LAB11.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB11-output.png`](1BM24CS264-CN-LAB11-output.png)
- **Objective**: Configure an enterprise multi-switch topology interconnecting multiple department hosts (PC0 to PC3). Verify broadcast domain separation and packet transmission.
- **Expected Observation**: Switching tables forward unicast packets efficiently between designated endpoints, and ICMP connectivity tests pass with 0% packet loss.

#### Screenshot:
![Program 11 Output](1BM24CS264-CN-LAB11-output.png)

---

### Program 12: Wireless LAN (WLAN) Configuration
- **Packet File**: [`1BM24CS264-CN-LAB12.pkt`](1BM24CS264-CN-LAB12.pkt)
- **Screenshot**: [`1BM24CS264-CN-LAB12-output.png`](1BM24CS264-CN-LAB12-output.png)
- **Objective**: Configure a Wireless LAN (WLAN) network integrating a Linksys WRT300N Wireless Router, edge switch, fixed PC, and wireless laptops equipped with wireless NICs (WPC300N).
- **Expected Observation**: Wireless clients associate over radio frequencies (SSID / wireless channel), obtain dynamic DHCP IP configurations, and successfully exchange packets across both wired and wireless infrastructure.

#### Screenshot:
![Program 12 Output](1BM24CS264-CN-LAB12-output.png)

---

### Program 13: Leaky Bucket Congestion Control Algorithm
- **Source Code**: [`1BM24CS264-CN-PRG13-LeakyBucket.py`](1BM24CS264-CN-PRG13-LeakyBucket.py)
- **Output Screenshot**: [`1BM24CS264-CN-PRG13-output.png`](1BM24CS264-CN-PRG13-output.png)
- **Objective**: Implement the Leaky Bucket traffic shaping algorithm to prevent network congestion by regulating variable-rate incoming traffic into a constant, smoothed output rate.
- **Algorithm**:
  1. Initialize bucket capacity (`cap`), constant transmission / processing rate (`process`), and current stored packet count (`count = 0`).
  2. For each time interval (second), receive incoming packets of size $P$:
     - Add incoming packets to the buffer: `count += P`.
     - If `count > cap`, calculate dropped packets: `drop = count - cap`, and clamp buffer to capacity: `count = cap`.
     - Transmit packets at constant rate: `sent = min(count, process)`.
     - Update remaining buffer: `count -= sent`.
  3. After all incoming packets arrive, continue draining remaining buffered packets at constant rate until the bucket is empty (`count == 0`).

#### How to Run:
```bash
python 1BM24CS264-CN-PRG13-LeakyBucket.py
```

#### Screenshot:
![Program 13 Leaky Bucket Output](1BM24CS264-CN-PRG13-output.png)

---

### Program 14: TCP Socket Client-Server File Transfer
- **Source Code**: [`1BM24CS264-CN-PRG14-TCP-FileTransfer.py`](1BM24CS264-CN-PRG14-TCP-FileTransfer.py)
- **Output Screenshot**: [`1BM24CS264-CN-PRG14-output.png`](1BM24CS264-CN-PRG14-output.png)
- **Objective**: Implement connection-oriented client-server communication using TCP stream sockets (`SOCK_STREAM`) where the client requests a specific file from the server and displays its contents upon reception.
- **Operation**:
  1. **Server**: Creates a TCP stream socket, binds to IP and port (`127.0.0.1:65432`), listens for connections, accepts incoming client connection, receives requested filename, reads file from disk, and sends file content over the connection.
  2. **Client**: Connects to the server over TCP, sends requested filename (`sample.txt`), receives data buffer, and displays file contents.

#### How to Run:
```bash
# Run complete standalone demonstration:
python 1BM24CS264-CN-PRG14-TCP-FileTransfer.py

# Or run server and client in separate terminals:
python 1BM24CS264-CN-PRG14-TCP-FileTransfer.py --server
python 1BM24CS264-CN-PRG14-TCP-FileTransfer.py --client sample.txt
```

#### Screenshot:
![Program 14 TCP Output](1BM24CS264-CN-PRG14-output.png)

---

### Program 15: UDP Socket Client-Server File Transfer
- **Source Code**: [`1BM24CS264-CN-PRG15-UDP-FileTransfer.py`](1BM24CS264-CN-PRG15-UDP-FileTransfer.py)
- **Output Screenshot**: [`1BM24CS264-CN-PRG15-output.png`](1BM24CS264-CN-PRG15-output.png)
- **Objective**: Implement connectionless client-server communication using UDP datagram sockets (`SOCK_DGRAM`) for lightweight file transfer without three-way handshake overhead.
- **Operation**:
  1. **Server**: Creates a UDP datagram socket, binds to port `5005`, waits to receive datagram with `recvfrom()`, extracts filename and client address, reads file content, and sends datagram reply back with `sendto()`.
  2. **Client**: Creates UDP socket, sends filename datagram to server address, waits for response datagram, and displays received file content.

#### How to Run:
```bash
# Run complete standalone demonstration:
python 1BM24CS264-CN-PRG15-UDP-FileTransfer.py

# Or run server and client in separate terminals:
python 1BM24CS264-CN-PRG15-UDP-FileTransfer.py --server
python 1BM24CS264-CN-PRG15-UDP-FileTransfer.py --client sample.txt
```

#### Screenshot:
![Program 15 UDP Output](1BM24CS264-CN-PRG15-output.png)

---

### Program 16: Cyclic Redundancy Check (CRC-CCITT) Error Detection
- **Source Code**: [`1BM24CS264-CN-PRG16-CRC.c`](1BM24CS264-CN-PRG16-CRC.c) *(also accessible as [`1BM24CS264-CN-PartB_4.c`](1BM24CS264-CN-PartB_4.c))*
- **Output Screenshot**: [`1BM24CS264-CN-PRG16-output.png`](1BM24CS264-CN-PRG16-output.png)
- **Objective**: Implement error detection using the Cyclic Redundancy Check (CRC) polynomial code in C using the CRC-CCITT generator polynomial ($x^{16} + x^{12} + x^5 + 1$).
- **Algorithm**:
  1. Given a binary data word of length $k$ and a generator polynomial of length $n$.
  2. Append $(n - 1)$ zeros to the data word.
  3. Perform modulo-2 binary division (using bitwise XOR operations) between the appended message and the generator.
  4. The remainder from division constitutes the CRC checksum.
  5. Append the checksum to the original message to form the transmitted codeword.
  6. At the receiver, divide the incoming message by the generator polynomial. A zero remainder confirms error-free transmission; a non-zero remainder signals transmission corruption.

#### How to Compile and Run:
```bash
gcc -o crc 1BM24CS264-CN-PRG16-CRC.c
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
Result: Received polynomial is error-free (No transmission error detected)
```

#### Screenshot:
![Program 16 CRC Output](1BM24CS264-CN-PRG16-output.png)

---

## How to Run the Simulations

1. **Prerequisites**: Install **Cisco Packet Tracer** (v8.x recommended), **Python 3.x**, and **GCC** (for C programs).
2. **Packet Tracer Simulations (Programs 1 to 12)**:
   - Double-click any `.pkt` file or open it via **File → Open** in Cisco Packet Tracer.
   - Verify interface status lights transition from red/amber to green.
   - Test connectivity using **Command Prompt** (`ping <target-ip>`) or Packet Tracer PDU simulation mode.
3. **Network Programming & Algorithms (Programs 13 to 16)**:
   - Run Python programs: `python 1BM24CS264-CN-PRG13-LeakyBucket.py`, `python 1BM24CS264-CN-PRG14-TCP-FileTransfer.py`, `python 1BM24CS264-CN-PRG15-UDP-FileTransfer.py`.
   - Compile and execute C program: `gcc -o crc 1BM24CS264-CN-PRG16-CRC.c && ./crc`.
   - Alternatively, open and execute [`Part_B_Lab_Programs.ipynb`](Part_B_Lab_Programs.ipynb) directly in Google Colab or JupyterLab.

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
- Implement traffic shaping using the Leaky Bucket algorithm to smooth bursty traffic.
- Design and implement client-server socket communication over TCP and UDP protocols in Python.
- Programmatically implement modulo-2 polynomial division for CRC error detection in data communication.
