# Cisco CCNA Course Notes: From Network Fundamentals to Layer 2 Security
![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-Labs-1BA0D7?style=flat&logo=cisco&logoColor=white)

A practical, hands-on documentary of my NetworkChuck Summer CCNA learning journey mainly core networking concepts, physical infrastructure, Cisco IOS CLI workflows, routing, switching, and Layer 2 security.

Every notes and labs in this repository is sourced from varied training materials, enterprise scenarios, and self-built topologies to expose me to different network designs and failure modes.

---

## Table of Contents
1. [Network Fundamentals & Core Devices](#1-network-fundamentals--core-devices)
2. [Physical Infrastructure, Cabling & PoE](#2-physical-infrastructure-cabling--poe)
3. [Models, Design & Planning](#3-models-design--planning)
4. [Cisco IOS Basics & Switch Foundations](#4-cisco-ios-basics--switch-foundations)
5. [IP Addressing, Routing & NAT](#5-ip-addressing-routing--nat)
6. [Advanced Switching](#6-advanced-switching)
7. [Dynamic Routing & FHRPs](#7-dynamic-routing--fhrps)
8. [Network Security & Discovery](#8-network-security--discovery)

---

## 1. Network Fundamentals & Core Devices

### What is a Network?
* **Main Idea:** Devices talking to each other to share data and move traffic from point A to point B.
* **Purpose:** Enables communication and resource sharing—even two devices successfully talking to each other counts as a real network.
* **Key Takeaways:**
  * **Switch:** Connects devices inside a local network (Layer 2, forwards intelligently using MAC addresses).
  * **Router:** Connects different networks together (moves traffic between your LAN and other networks/internet).
  * **Firewall:** Protects networks by allowing good traffic and blocking bad traffic.
  * **Wireless Access Point (AP):** Connects to a switch and extends the local network wirelessly without cables.

### Switch vs. Hub
* **Main Idea:** A switch intelligently connects devices on a local network using hardware addresses.
* **Purpose:** Replaces dumb hubs that flood traffic out of every port, reducing unnecessary noise.
* **Key Takeaways:**
  * Learns device locations from incoming **source MAC addresses** and stores them in the **CAM table**.
  * Forwards frames using the **destination MAC address**, making it a **Layer 2** device dealing in frames.

### Client & Server
* **Main Idea:** A client requests data or services; a server provides them.
* **Purpose:** Clarifies traffic flow when designing or troubleshooting applications.
* **Key Takeaways:**
  * Any device initiating a request or sending data (even a security camera) can act as a client.
  * **Troubleshooting tip:** Always ask, *"Who is the client, and what server is it trying to reach?"*

### LAN vs. WAN
* **Main Idea:** LAN is the network inside a limited local area; WAN connects separate locations across large distances.
* **Purpose:** Distinguishes internal local communication from external site-to-site or internet connectivity.
* **Key Takeaways:**
  * **LAN** = Inside (registers, office PCs, printers, Wi-Fi clients, smart TVs).
  * **WAN** = Outside (leased lines, MPLS, Metro Ethernet, or public internet with VPNs).
  * Choose WAN options based on **business need, cost, performance, and geography**—not technology labels.

### MPLS & Metro Ethernet
* **Main Idea:** Carrier-managed private WAN technologies used to link business sites.
* **Purpose:** Connects branches or high-speed data centers privately without relying solely on the public internet.
* **Key Takeaways:**
  * **MPLS (Multiprotocol Label Switching):** Provider-managed private WAN often called a **Layer 2.5** technology. Uses **CE** (Customer Edge) and **PE** (Provider Edge) routers; historically great for connecting many branches privately.
  * **Metro Ethernet:** Often Layer 2 (feels like extending Ethernet between sites). Great for high-speed links between major sites like corporate and a data center.
  * Metro Ethernet topologies: **E-Line** (point-to-point), **E-LAN** (multipoint), and **E-Tree** (hub-and-spoke).

### Hybrid Cloud
* **Main Idea:** Combining on-premises infrastructure with cloud services.
* **Purpose:** Balances agility with control and compliance.
* **Key Takeaways:**
  * **Cloud** excels at speed, elasticity, and modern services.
  * **On-prem** still matters for control, compliance, and performance-sensitive workloads.
  * Hybrid cloud wins when both environments are managed consistently without operational chaos.

---

## 2. Physical Infrastructure, Cabling & PoE

### Bits and Bytes
* **Main Idea:** A **bit** is a single `0` or `1`; a **byte** is 8 bits grouped together.
* **Purpose:** Defines how we measure network speed and data capacity.
* **Key Takeaways:**
  * Scale: Byte → Kilobyte → Megabyte → Gigabyte → Terabyte.
  * *"A bit is what the computer sends. A byte is what we tend to recognize."*

### Ethernet Cables & Interference (UTP vs. STP)
* **Main Idea:** Copper Ethernet cables contain **4 twisted pairs** (8 wires total) inside an outer jacket.
* **Purpose:** Twisting fights **EMI** (Electromagnetic Interference) and **crosstalk** (signals bleeding into each other).
* **Key Takeaways:**
  * **UTP (Unshielded Twisted Pair):** Standard office cable with no extra metallic shield.
  * **STP (Shielded Twisted Pair):** Adds metallic shielding for noisy environments like factories.
  * Standard maximum copper Ethernet run length is **100 meters (328 feet)**.
  * **T568B wire order:** White-Orange, Orange, White-Green, Blue, White-Blue, Green, White-Brown, Brown.

### Cable Categories (Quick Reference)

| Category | Max Speed | Max Distance | Common Use |
| :--- | :--- | :--- | :--- |
| **Cat5e** | 1 Gbps | 100 meters | Office PCs, desk phones, standard APs |
| **Cat6** | 10 Gbps | ~55 meters | Short high-speed runs |
| **Cat6a** | 10 Gbps | 100 meters | Full-distance 10 Gbps building runs |
| **Cat8** | 40 Gbps | ~30 meters | Short high-speed data center runs |

### Straight-Through, Crossover & Auto MDI-X
* **Main Idea:** Pinout wiring determines how devices transmit and receive on copper cables.
* **Purpose:** Ensures transmit pins meet receive pins properly.
* **Key Takeaways:**
  * **Straight-Through:** Unlike devices (PC to switch).
  * **Crossover:** Similar devices (switch to switch, PC to PC).
  * **Auto MDI-X:** Automatically negotiates pinouts on most modern hardware.

### Power over Ethernet (PoE)
* **Main Idea:** Delivers both **data and electrical power** over the same Ethernet cable.
* **Purpose:** Simplifies deployments of IP phones, cameras, and APs with less electrical work.
* **Key Takeaways:**
  * **PSE (Power Sourcing Equipment):** The switch providing power.
  * **PD (Powered Device):** The endpoint receiving power.
  * **Active PoE:** Smart; negotiates power first using **CDP** or **LLDP**.
  * **Passive PoE:** Always sends power with no handshake or negotiation.
  * **Real-World Tip:** Always check **per-port wattage** AND the switch's **total PoE power budget**.

| PoE Type | Standard | Power per Port |
| :--- | :--- | :--- |
| **Type 1** | 802.3af | Up to 15.4 W |
| **Type 2 (PoE+)** | 802.3at | Up to 30 W |
| **Type 3 (Cisco UPOE)** | 802.3bt | Up to 60 W |
| **Type 4** | 802.3bt | Up to 90 W |

### Fiber Optic Cables
* **Main Idea:** Transmits data using light instead of electricity.
* **Purpose:** Provides higher speed, longer distances, and immunity to electrical interference.
* **Key Takeaways:**
  * **Multimode:** Shorter runs.
  * **Single-mode:** Longer runs.
  * Requires matched connectors/modules and more careful handling than copper.

---

## 3. Models, Design & Planning

### OSI vs. TCP/IP Models
* **Main Idea:** Communication models explain how data travels from an application down to the wire and back.
* **Purpose:** **TCP/IP** is the practical model behind universal networking; **OSI** is the conceptual model used to describe and troubleshoot layers.
* **Key Takeaways (YouTube Example):** Browser requests video (**App**), formats/encrypts it (**Presentation**), maintains connection (**Session**), picks TCP/UDP & ports (**Transport**), and lower layers move it across the network.

| Layer # | OSI Layer | TCP/IP (RFC 1122) | Key Focus |
| :---: | :--- | :--- | :--- |
| **7** | Application | Application | Services & protocols apps use (e.g., web traffic) |
| **6** | Presentation | Application | Data formatting & encryption |
| **5** | Session | Application | Keeps communication sessions going |
| **4** | Transport | Transport | TCP / UDP and port numbers |
| **3** | Network | Network | IP addresses and routing between networks |
| **2** | Data Link | Link | MAC addresses and local frame delivery |
| **1** | Physical | Link | Cables, signals, NICs, electrical/wireless transmission |

### Campus Network Design: Two-Tier vs. Three-Tier
* **Main Idea:** Hierarchical templates that organize switches before you touch hardware.
* **Purpose:** Provides redundancy, scalability, and clean traffic flow.
* **Key Takeaways:**
  * **Access Layer:** End-user layer (PCs, printers, IP phones, APs).
  * **Distribution Layer:** Consolidation point; connect each access switch to **both** distribution switches for redundancy.
  * **Core Layer:** Central backbone linking multiple buildings cleanly.
  * **Rule of thumb:** 1–2 buildings → **Two-Tier (Collapsed Core)**. 3+ buildings → **Three-Tier**.

### Data Center Design: Spine-Leaf
* **Main Idea:** Every **leaf switch** connects to every **spine switch**.
* **Purpose:** Delivers predictable, fast east-west traffic for massive compute environments.
* **Key Takeaways:**
  * Any server on any leaf reaches any server on any other leaf in a **maximum of 2 hops** (leaf → spine → leaf).

### RFPs, Diagrams & Staging
* **Main Idea:** Good networks start with business needs, visual documentation, and safe lab staging.
* **Purpose:** Prevents costly design mistakes and makes troubleshooting maintainable.
* **Key Takeaways:**
  * **RFP (Request for Proposal):** Read between the lines—look for traffic types, uptime expectations, and dependencies (e.g., *"video surveillance"* means constant bandwidth, storage, and security segmentation).
  * **Network Diagrams:** Logical diagrams should map directly to physical gear with exact port-to-port connections.
  * **Staging:** Pre-configure and test gear safely before deployment.
  * **Optimization:** Don't build and walk away—monitor performance to catch drift early.

### The Three Network Roles
* **Main Idea:** Division of responsibility across a network's lifecycle.
* **Purpose:** Separates vision, building, and daily operations.
* **Key Takeaways:**
  * **Network Architect:** The planner with the blueprint and vision.
  * **Network Engineer:** The builder who turns designs into live configs.
  * **Network Administrator:** Keeps the lights on via daily maintenance and monitoring.

---

## 4. Cisco IOS Basics & Switch Foundations

### Packet Tracer Essentials
* **Main Idea:** Software lab simulator for practicing topologies safely.
* **Purpose:** Builds hands-on skill without needing physical racks.
* **Key Takeaways:**
  * Turn on preferences to show port labels/connections clearly, stay functional (not overly fancy), use **Simulation Mode** to watch packet flow, and save often.

### Cisco IOS Base Configuration & Saving/Resetting
* **Main Idea:** A repeatable baseline configuration every new Cisco device needs.
* **Purpose:** Secures access, labels hardware, and builds CLI confidence.
* **Key Takeaways:**
  * **Core Baseline Items:** Hostname, `banner motd`, `enable secret`, console & VTY passwords, `service password-encryption`, management IP on `VLAN 1`, port descriptions.
  * **Running vs. Startup Config:** `running-config` is active right now; `startup-config` is saved in NVRAM for reboots.
  * **Core CLI Commands:**
    ```cisco
    show running-config                 ! Active configuration (alias: show run)
    show startup-config                 ! Saved configuration
    show ip interface brief             ! Quick interface IP & up/down summary
    copy running-config startup-config  ! Save config (alias: wr)
    erase startup-config                ! Reset saved config (alias: write erase)
    reload                              ! Reboot device (choose 'no' if prompted to save)
    ```

### How Switches Learn & Tracing Devices (CAM Table)
* **Main Idea:** Switches learn source MACs into the **CAM table**, flood broadcasts, and forward known unicast frames intelligently.
* **Purpose:** Keeps local traffic fast and maps IP addresses to physical switch ports.
* **Key Takeaways:**
  * **ARP** bridges IP addresses to MAC addresses locally; routers stop broadcasts from crossing networks.
  * **Device-Tracking Workflow:**
    1. Start with the target **IP address** and generate traffic (`ping`).
    2. Run `show arp` to find its **MAC address**.
    3. Run `show mac address-table` to find the **port**.
    4. If the port leads to another switch, run `show cdp neighbors` and repeat until you hit the endpoint.

### Configuring Switch & Router Interfaces
* **Main Idea:** Intentional interface setup ensures readable, reliable, and mismatch-free links.
* **Purpose:** Eliminates sneaky speed/duplex issues and simplifies administration.
* **Key Takeaways:**
  * **Speed** = link rate (e.g., 100 Mbps, 1 Gbps). **Duplex** = simultaneous send/receive (**Full duplex** = both at once; **Half duplex** = walkie-talkie style).
  * Use `interface range` for repeatable templates, add clear descriptions, and **keep ports `shutdown`** until IP/description/security settings are complete.
  * Assign management IPs intentionally (e.g., `.1` gateway, `.2`/`.3` switches).


### Basic Interface Counters
* **Main Idea:** `show interface <int>` reveals the physical and logical health story of a link.
* **Purpose:** Separates physical layer faults (bad cables/interference) from configuration problems.
* **Key Takeaways:**
  * Start with `show ip interface brief`, then inspect `show interface gigabit 0/0` (or `show interface status`).
  * Key indicators to watch: MAC address, state, speed, duplex, load, traffic rates, input/output errors, **CRCs (Cyclic Redundancy Check)**, **FCS (Frame Check Sequence)**, collisions, and late collisions. Rising CRC/FCS errors usually point to a **physical issue**.


### Securing Unused Switch Ports (Basics)
* **Main Idea:** Open switch ports are invitations unless intentionally disabled.
* **Purpose:** Reduces physical attack surface on access switches.
* **Key Takeaways:**
  * Use `shutdown` to make unused ports **administratively down** (won't come up even if plugged in).
  * Strategy: *Make unused ports dead, available ports isolated, and active ports trust only expected hardware.*

---

## 5. IP Addressing, Routing & NAT

### Local, Static, Default & Dynamic Routing (EIGRP)
* **Main Idea:** Routers know directly attached networks automatically, but need rules or protocols to reach remote networks.
* **Purpose:** Moves packets across separate LANs and out to the internet.
* **Key Takeaways:**
  * **Connected Route:** Created automatically when an interface has an IP and is up; disappears if the interface goes down.
  * **Static Route:** Manually teaches a router a remote path (usually via next-hop IP). **Two-way routing is required**—the return route must exist too!
  * **Default Route:** Used when no more specific match exists (typically points to the ISP):
    ```cisco
    ip route 0.0.0.0 0.0.0.0 <next-hop-ip>
    ```
  * **Dynamic Routing (EIGRP):** Routers in the same AS/group (`router eigrp 1`) form neighbors and share routes automatically. Only run EIGRP where routers should form neighbors.


### Documenting the Routed Network
* **Main Idea:** Maintain an accurate asset inventory spreadsheet of routed gear.
* **Purpose:** Speeds up troubleshooting, upgrades, and audits.
* **Key Takeaways:**
  * Track: device name, model, serial number, interface, MAC address, IP address, purchase date, in-service date, warranty, and firmware version.


### NAT (Network Address Translation)
* **Main Idea:** Translates private internal IP addresses to public addresses so traffic can traverse the internet and return.
* **Purpose:** Conserves IPv4 space and enables private LANs to reach public networks.
* **Key Takeaways:**
  * **Cisco NAT Terminology:**
    * **Inside Local:** Our private IP.
    * **Inside Global:** Our public translated IP.
    * **Outside Global:** Destination's public IP.
    * **Outside Local:** Destination's IP represented locally in private form.
  * **NAT Types:**
    * **Static NAT:** Permanent 1-to-1 mapping (best for internally hosted servers).
    * **Dynamic NAT:** Temporary 1-to-1 mapping from a public pool (limited by pool size).
    * **NAT Overload (PAT):** Many-to-one mapping tracking **port numbers** (most common; can use a pool or directly overload the ISP interface).
  * **Packet Tracer Tip:** Use a router as the ISP (with Loopbacks like `1.1.1.1` / `8.8.8.8`) instead of the magic Cloud object.
  * **Troubleshooting order:** (1) Check static mapping / ACL / pool & interface roles, (2) Can inside host reach gateway? (3) Can router reach next hop?


### Subnetting, Binary & VLSM
* **Main Idea:** Dividing large IP networks into right-sized segments.
* **Purpose:** Reduces broadcast domains and uses IP space efficiently without wasting addresses.
* **Key Takeaways:**
  * **Decimal-to-Binary:** Start at `128`, ask *"Does it fit?"* If yes, write `1` and subtract; if no, write `0`. Continue down to `1`.
  * **Key Formulas:** Subnets = $2^x$ ($x$ = borrowed subnet bits); Usable hosts = $2^y - 2$ ($y$ = remaining host bits).
  * **Classful Defaults:** Class C (`/24`), Class B (`/16`, 2 host octets), Class A (`/8`, 3 host octets / 16M+ hosts).
  * **Reverse Engineering a Mask:** Start with the mask → find the **increment** → list network, valid hosts, and broadcast ranges.
  * **VLSM (Variable Length Subnet Masking):** Always allocate the **largest subnet requirement first**, then work down to smaller ones.

---

## 6. Advanced Switching

### VLANs & 802.1Q Trunks
* **Main Idea:** VLANs logically segment switches into isolated broadcast domains; trunks carry multiple VLANs between switches using **802.1Q** tagging.
* **Purpose:** Improves **scalability** and **security** by separating guest, internal, management, and camera traffic.
* **Key Takeaways:**
  * **1 VLAN = 1 Broadcast Domain = 1 IP Subnet.**
  * **Native VLAN:** Where untagged traffic goes on a trunk (must match on **both ends** of the trunk!).
  * **CLI Trap:** Typing `switchport trunk allowed vlan 10` *overwrites* the allowed list to only VLAN 10 instead of adding it!
  * **Basic Commands:**
    ```cisco
    vlan 10
    interface fa0/1
     switchport mode access
     switchport access vlan 20
    ```

### Inter-VLAN Routing (Router-on-a-Stick)
* **Main Idea:** Routes traffic between separate VLANs using one physical router interface split into virtual **subinterfaces**.
* **Purpose:** Allows isolated VLANs to communicate securely through a Layer 3 gateway.
* **Key Takeaways:**
  * Each subinterface uses **802.1Q encapsulation** tied to a VLAN ID and gets an IP that serves as that VLAN's default gateway.
  * The connected switch port **must** be configured as a trunk.


### Avoiding DTP & VTP
* **Main Idea:** **DTP** negotiates trunk links (`auto` / `desirable`); **VTP** replicates VLAN databases across switches (`Server`, `Client`, `Transparent`).
* **Purpose:** Understanding them helps prevent accidental trunks or wiped VLAN databases.
* **Key Takeaways:**
  * **Best Practice:** Disable DTP (`switchport nonegotiate` + manual port mode) and set VTP to **`vtp mode transparent`** unless explicitly required.


### Spanning Tree Protocol (STP / PVST+ / RSTP / MST)
* **Main Idea:** Loop-prevention protocol that detects redundant switch paths and blocks extra ports to stop broadcast storms.
* **Purpose:** Keeps backup links on standby without letting frames loop infinitely.
* **Key Takeaways:**
  * **PVST+:** Cisco runs one STP instance **per VLAN** (allows load balancing across links).
  * **Link Costs to Memorize:** `100 Mbps = 19` | `1 Gbps = 4`.
  * **Bridge ID:** Priority + MAC address (**lowest wins** Root Bridge election; BPDUs are sent every 2 seconds).
  * **Priority Increments:** Must be multiples of `4096` (e.g., `spanning-tree vlan 1 priority 4096` or shortcuts `root primary` / `root secondary`).
  * **Port Selection Tiebreakers (in order):** (1) Lowest cost to root, (2) Lowest Bridge ID, (3) Lowest port number.
  * **Port Types:** Root Port (best path to root), Designated Port (forwarding; all ports on Root Bridge are DP), Blocked Port (everything else).
  * **Classic STP States (~50 sec recovery):** Blocking (20s) → Listening (15s) → Learning (15s) → Forwarding.
  * **Three Flavors:** Classic STP (slow), **Rapid PVST+** (fast, Cisco production standard: `spanning-tree mode rapid-pvst`), and **MST** (large-scale).


### PortFast & BPDU Guard
* **Main Idea:** Companion features enabled on access ports connected to end devices.
* **Purpose:** Speeds up client connectivity while blocking rogue switches.
* **Key Takeaways:**
  * **PortFast:** Skips listening/learning states so endpoints get network/DHCP access immediately (`spanning-tree portfast` or `spanning-tree portfast default`).
  * **BPDU Guard:** Immediately puts a port into **`err-disabled`** if it receives a BPDU (`spanning-tree bpduguard enable`). Recover with `shutdown` then `no shutdown`.


### EtherChannel (Link Aggregation / LAG)
* **Main Idea:** Bundles multiple physical links between the same pair of switches into one logical `Port-Channel`.
* **Purpose:** Increases aggregate bandwidth, keeps redundancy, and lets STP treat the bundle as a single link (no blocked parallel links).
* **Key Takeaways:**
  * **Three Modes:** Static (no negotiation—risky if mismatched), **PAgP** (Cisco proprietary), **LACP** (industry standard—recommended).
  * All member ports **must match** speed, duplex, VLANs, and trunk/access mode. Make future changes on the `Port-Channel` interface.
  * Load balancing hashes traffic (`src-mac`, `dst-mac`, `src-dst-mac`, `src-ip`, `dst-ip`, `src-dst-ip`).
  * **Verify:** `show etherchannel summary`, `show etherchannel load-balance`, and `show spanning-tree`.
    ```cisco
    channel-group 1 mode active   ! Enables LACP
    ```

---

## 7. Dynamic Routing & FHRPs

### Routing Protocol Categories
* **Main Idea:** Dynamic protocols automate route discovery for **adaptability** (automatic failover) and **scalability**.
* **Purpose:** Eliminates manually maintaining static routes in growing networks.
* **Key Takeaways:**
  * **IGP** (inside an organization) vs. **EGP** (external/internet—**BGP**).
  * **Distance Vector:** Learns by neighbor rumor (lighter, sees less).
  * **Link State:** Learns by building a full map (faster convergence, more resources—e.g., **OSPF**).
  * **Path Vector:** Scales massive policy-based routing (**BGP**).


### Administrative Distance (Lower Wins!)

| Route Source | Administrative Distance |
| :--- | :---: |
| **Directly Connected** | `0` |
| **Static Route** | `1` |
| **OSPF** | `110` |
| **RIP** | `120` |


### OSPF Basics, Troubleshooting & Scaling
* **Main Idea:** Open-standard link-state IGP that forms neighbor relationships and shares LSAs to map the network.
* **Purpose:** Fast, scalable internal routing across multi-vendor environments.
* **Key Takeaways:**
  * The `network` command uses an **inverse wildcard mask** to both activate OSPF on interfaces and advertise subnets. Use **`passive-interface`** to advertise a subnet without forming neighbors.
  * **Key LSAs:** **Type 1** (normal router's own links), **Type 2** (DR), **Type 3** (ABR summary from another area), **Type 5** (ASBR external routes).
  * **Troubleshooting Commands:**
    ```cisco
    show ip ospf neighbor         ! Always start here—check neighbor states
    show ip protocols             ! Active routing protocols & advertised networks
    show ip ospf interface brief  ! Verify OSPF interfaces and roles
    show ip ospf database         ! View the link-state database
    clear ip ospf process         ! Restart OSPF (lab friendly; disruptive in prod)
    ```

### First Hop Redundancy Protocols (FHRPs)
* **Main Idea:** Provides redundant default gateways for hosts that can only be configured with one gateway IP.
* **Purpose:** Protects endpoints when their primary router fails.
* **Key Takeaways:**
  * **HSRP:** Cisco-centric (heavily tested on CCNA).
  * **VRRP:** Industry standard (common in production).
  * **GLBP:** Adds active load balancing alongside failover.

---

## 8. Network Security & Discovery

### Access Control Lists (ACLs)
* **Main Idea:** Ordered lists of `permit`/`deny` matching rules; the attached feature decides what happens (traffic filtering, NAT, route filtering, QoS, security).
* **Purpose:** Controls which traffic is allowed, denied, translated, or prioritized.
* **Key Takeaways:**
  * **Order matters:** Top-down matching—a misplaced `permit` above a `deny` changes everything.
  * Prefer **named ACLs** (`ip access-list standard <NAME>`) and sequence numbers for readability.
  * **Single Host Match:** `host 10.x.x.x` equals `10.x.x.x 0.0.0.0`.
  * **Extended ACL Mental Model:** Choose **protocol → source → destination → port/ICMP type**.
    
### Link Layer Discovery Protocol (LLDP)
* **Main Idea:** Industry-standard, multi-vendor neighbor discovery protocol.
* **Purpose:** Lets directly connected devices share identity, capabilities, VLAN details, and PoE power needs across mixed-vendor networks.

| Protocol | Port / Type | Protocol | Port / Type |
| :--- | :--- | :--- | :--- |
| **FTP** | TCP `21` | **HTTP** | TCP `80` |
| **SSH** | TCP `22` | **POP3** | TCP `110` |
| **Telnet** | TCP `23` | **IMAP** | TCP `143` |
| **SMTP** | TCP `25` | **HTTPS** | TCP `443` |
| **DNS** | UDP `53` | **Ping** | ICMP Echo |


### CIA Triad, Risk & Security Threats
* **Main Idea:** Security balances **Confidentiality** (private), **Integrity** (accurate/trustworthy), and **Availability** (accessible when needed).
* **Purpose:** Frames vulnerabilities, threats, and exploits systematically.
* **Key Takeaways:**
  * **Vulnerability** = weakness | **Threat** = what could exploit it | **Exploit** = actual method used.
  * **Threat Families:** DoS (availability), Spoofing (impersonation), Man-in-the-Middle (intercepting), Reflection/Amplification (multiplied impact), Reconnaissance (intel gathering), Malware (ransomware, worms, viruses, backdoors).
  * **Password Hygiene:** Long unique passwords, password manager, MFA, no reuse, extra protection for admin accounts.

### Layer 2 Security: Port Security, DHCP Snooping & DAI
* **Main Idea:** Three essential switch defenses that protect the access layer from rogue devices and spoofing.
* **Purpose:** Controls hardware access, stops rogue DHCP servers, and blocks ARP-based Man-in-the-Middle attacks.
* **Key Takeaways:**
  * **Port Security:** Limits allowed MAC addresses per port. Violation modes:
    * **Protect:** Drops unauthorized traffic silently (no log, port stays up).
    * **Restrict:** Drops traffic, **logs violation**, port stays up.
    * **Shutdown (Default):** Logs violation and puts port in **`err-disabled`**.
  * **DHCP Snooping:** Only allows DHCP offers on explicitly **trusted ports** (`ip dhcp snooping` globally + per-VLAN). Think: *Where is my real DHCP server, and which path do offers take?*
  * **DAI (Dynamic ARP Inspection):** Inspects ARP messages using DHCP snooping bindings to block spoofed ARP packets. Enable DHCP snooping first, enable DAI for target VLANs, and trust uplink interfaces.

