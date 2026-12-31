# CCNA class notes

The notes for Classes 1, 2, and 3 draw on the saved class chats. The Class 5 notes also draw on automatic captions. The notes for Classes 7, 8, 9, 10, 11, and 12 use the saved chats and automatic transcripts. Timestamps show elapsed time from the start of each recording.

[Links shared in class chats](Chat-Links.md) · [Download the class recordings](https://github.com/muhammadsaqlain-tech/CCNA/releases/tag/classes-2026-12)

## Class 1 — Orientation · 24 November 2026

- **17:49 — Careers.** Students asked about jobs after the CCNA. A network administrator monitors connectivity and configures devices. A network engineer also designs and implements networks.
- **31:08 and 1:22:21 — Certification.** Students asked about certification renewal and possible changes to the exam outline. Both questions were left open in the saved chat.
- **26:16 — Class link.** [WhatsApp group invitation](https://chat.whatsapp.com/LaAxCMLtrDYEUbXfyI3vii)

## Class 2 — Introduction to networks · 26 November 2026

- **09:21 — Course access.** A student asked about Cisco Networking Academy enrollment. For previous recordings, the chat directed students to the Classroom section of the Saylani learning platform.
- **56:57–1:06:08 — How distant networks connect.** Submarine fiber-optic cables carry data across oceans. At a cable landing station, a submarine cable connects to a network on land.
- **Map exercise.** Choose a landing point near Pakistan, select a cable, and trace it to the other landing points it connects. The route taken by a particular internet connection may differ. [Submarine Cable Map](https://www.submarinecablemap.com/)

## Class 3 — Networking quiz and Packet Tracer · 1 December 2026

- **18:18 — Packet Tracer practice.** A student asked how to download Packet Tracer. To practice local connectivity, connect two PCs to one switch. Assign them 192.168.1.10/24 and 192.168.1.11/24. On the first PC, run `ping 192.168.1.11` to test whether the second PC responds.
- **22:38–25:41 — OSI layers.** At Layer 2, a switch forwards an Ethernet frame using its destination MAC address. At Layer 3, a router forwards an IP packet. At Layer 4, TCP provides reliable delivery and retransmits missing data.
- **36:41–41:46 — Switching and configuration.** On Cisco IOS, `copy running-config startup-config` saves the active configuration for the next startup. ARP finds the MAC address of a local IPv4 next hop. In classic Spanning Tree Protocol (STP), a port in the learning state learns MAC addresses before it starts forwarding user frames.
- **59:08–1:04:46 — DHCP and routing.** DHCP supplies IP settings to clients. The server uses UDP port 67 and the client uses UDP port 68. On Cisco IOS, `show ip route` displays the IPv4 routing table.
- **07:12 — Class link.** [WhatsApp group invitation](https://chat.whatsapp.com/JbPM8d5bBC4D4xPR0Ncqgm)

### Worked example · 26:59 and 43:09

What is the usable host range for **192.168.10.130/26**?

1. IPv4 addresses have 32 bits. A /26 prefix leaves 32 − 26 = **6 host bits**.
2. Six host bits give 2⁶ = **64 addresses per subnet**.
3. Count in blocks of 64 in the last octet. The blocks start at **0, 64, 128, and 192**.
4. The last octet, **130**, falls in **128–191**. The network address is **192.168.10.128** and the broadcast address is **192.168.10.191**.
5. Exclude those two addresses. The usable range is **192.168.10.129–192.168.10.190**, giving **62 host addresses**.

## Class 5 — Message delivery and network performance · 8 December 2026

- **Unicast, multicast, and broadcast.** A PC sending data to one printer is an example of unicast. A stream sent to a selected group uses multicast. An ARP request sent to all devices in a local Ethernet broadcast domain is an example of broadcast.
- **Half-duplex and full-duplex.** Two people using walkie-talkies take turns transmitting. That illustrates half-duplex communication. On a full-duplex Ethernet link, both endpoints can send and receive at the same time.
- **Load balancing and failover.** With two internet links, load balancing can distribute traffic across both. Failover lets the second link take over when the first fails. The two features can be configured independently.
- **DHCP reservation.** To give a printer a consistent IP address, reserve an address on the DHCP server using the printer’s identifier, often its MAC address. The server can then assign the reserved address when the printer requests a lease.
- **Latency and quality of service (QoS).** Latency is the time data takes to reach its destination. A video call can have a noticeable delay even on a high-bandwidth link. During congestion, QoS can give voice traffic priority.
- **Class links.** [Wireless Network Watcher · 1:09:19](https://www.nirsoft.net/utils/wireless_network_watcher.html) · [Submarine Cable Map · 1:18:22](https://www.submarinecablemap.com/) · [Technical Viewpoint playlists · 1:49:29](https://www.youtube.com/@technicalviewpoint1903/playlists)


## Class 6 — Network types and Ethernet switching · 10 December 2026

- **20:53–26:49 — Packet Tracer setup.** The class shared the [Cisco lab downloads](https://www.netacad.com/resources/lab-downloads?courseLang=en-US) at 23:13 and [Packet Tracer resources](https://www.netacad.com/resources/lab/cisco-packet-tracer-resources?courseLang=en-US) at 24:54.
- **Network types.** Two PCs sharing files directly are peers. A PC requesting files from a dedicated server is a client. A LAN can connect devices within one office, while a WAN can connect offices across different cities.
- **1:43:05–1:45:40 — Broadcasts and ports.** A switch forwards an Ethernet broadcast through the other forwarding ports in the same VLAN. Fa0/1 and Fa0/2 are two separate FastEthernet interfaces.

### Packet Tracer practice · Follow a frame

1. Connect PC A to switch port Fa0/1 and PC B to Fa0/2 in the same VLAN. Give A the address 192.168.1.10/24 and B the address 192.168.1.11/24.
2. In Simulation mode, select ARP and ICMP. From A, run `ping 192.168.1.11`. Step through the first ARP request.
3. The switch learns A’s source MAC address on Fa0/1. The request has a broadcast destination and reaches B through Fa0/2.
4. B replies. The switch learns B’s MAC address on Fa0/2 and forwards the reply to A on Fa0/1. Run `show mac address-table dynamic` on the switch to verify both entries.
5. Follow the ICMP echo request. Match its destination MAC address to the table entry for Fa0/2.

## Class 7 — Packet Tracer workspaces and router setup · 15 December 2026

- **08:41–15:32 — Getting started.** The class shared a [Networking Academy account walkthrough](https://www.youtube.com/watch?v=GCdFpU89aGI) and [Cisco Packet Tracer resources](https://www.netacad.com/resources/lab/cisco-packet-tracer-resources?courseLang=en-US).
- **37:34–40:09 — Traffic direction.** From a PC’s perspective, a connection it starts to a server is outbound. A connection another device starts to a service on the PC is inbound.
- **1:05:58–1:14:33 — Logical and Physical views.** Use Logical view to see how devices connect. Switch to Physical view to find the branch office wiring closet and locate the switch in its rack.

### Packet Tracer practice · Name the backup router

1. **1:14:19** — Connect PC1’s FastEthernet0 interface to a free FastEthernet port on the branch switch.
2. **1:16:34–1:18:49** — Place the backup router in the rack. Connect the laptop to the router’s USB console port.
3. **1:20:26–1:21:24** — Power on the router and open **Desktop → Terminal** on the laptop. If the initial configuration dialog appears, answer `no`. At the router prompt, enter the following commands.

```text
enable
configure terminal
hostname Branch-Backup
end
```

The prompt should now read `Branch-Backup#`. To keep the name after a restart, run `copy running-config startup-config`.

## Class 8 — Ethernet cabling, console access and PoE · 17 December 2026

- **23:16–26:26 — Wired and wireless connections.** A phone can reach an access point over Wi-Fi while the access point connects to a switch over Ethernet. Ethernet can run over copper or optical fiber.
- **1:23:22–1:28:22 — Straight-through and crossover cables.** A straight-through cable uses the same wiring standard at both ends. A traditional 10/100 Mbps crossover cable uses T568A at one end and T568B at the other. Auto-MDIX lets a port adapt to either cable.
- **1:39:33–1:43:00 — Cable testing.** After crimping the connectors, check the pin mapping with a cable tester. On a straight-through cable, pin 1 connects to pin 1, pin 2 to pin 2, and so on through pin 8.
- **1:51:22–1:53:55 — Power over Ethernet (PoE).** A PoE switch can carry data and supply power to a compatible IP phone, camera or wireless access point over one copper cable.

### Packet Tracer practice · Console access and Ethernet · 1:47:55–1:50:56

1. Add a laptop and a switch. Use the light blue console cable to connect the laptop’s RS-232 port to the switch’s Console port.
2. Open **Desktop → Terminal**, accept the defaults and press Enter. The switch prompt is available before you assign an IP address.
3. Add a copper straight-through cable between the laptop’s Ethernet port and a switch FastEthernet port. Disconnect only the Ethernet cable and press Enter in Terminal. The console still works because it uses a separate connection.

## Class 9 — Fiber optics and network topologies · 22 December 2026

- **21:49–24:47 — Power over Ethernet.** A PoE switch can power an IP camera through its Ethernet cable. If the switch has no PoE ports, a compatible injector can add power between the switch and the camera.
- **30:03–35:26 — Optical fiber.** Fiber carries data as light. The glass strand cannot deliver electrical power to the camera, so a fiber link needs a power source at the far end. Single-mode fiber suits long links between sites. Multimode fiber is common on shorter links inside buildings.
- **41:57–42:53 — Network design.** Availability measures how much of the time a service is usable. Reliability describes how consistently it runs without failure. Scalability describes how well it handles growth.
- **1:24:33–1:31:16 — LAN topologies.** A bus shares a backbone, a ring forms a loop, and a star connects devices to a central switch. In a star, losing one PC’s cable isolates that PC. Losing the central switch affects every PC connected to it.
- **1:33:45–1:38:13 — WAN topologies.** A point-to-point link joins two sites. In a hub-and-spoke network, branches communicate through a central site. A full mesh gives every pair of sites a direct link.

### Worked example · Connecting four offices

1. Draw a head office and three branches. Connect each branch to the head office. This hub-and-spoke design needs **3 links**.
2. Add a link between each pair of branches. The resulting full mesh has **6 links** in total.
3. Cross out the head office. In the first drawing, the branches lose their paths to one another. In the second, all three branches still have direct links to each other.

## Class 10 — OSI, TCP/IP and the transport layer · 24 December 2026

- **26:29–30:18 — Models and protocols.** A reference model breaks communication into layers. A protocol defines the rules that devices follow when they exchange data. For example, HTTP defines how a web client requests a resource and how the server responds.
- **42:12–42:38 — Mapping the layers.** The four-layer TCP/IP model groups several OSI layers together.

| OSI layers | TCP/IP layer |
| --- | --- |
| 7 Application, 6 Presentation, 5 Session | Application |
| 4 Transport | Transport |
| 3 Network | Internet |
| 2 Data Link, 1 Physical | Link |

- **1:22:50–1:27:07 — Segmentation.** TCP divides an application’s byte stream into segments. IP carries each segment in a packet, and Ethernet carries the packet in a frame on the local link.
- **1:28:13–1:34:23 — TCP and UDP.** TCP uses sequence numbers, acknowledgments and retransmissions to deliver bytes in order. UDP sends independent datagrams without setting up a connection. A live voice call can use UDP because a late audio sample may be useless by the time it arrives.
- **1:35:25–1:35:53 — TCP handshake.** The client sends `SYN`, the server replies with `SYN-ACK`, and the client sends `ACK`. The connection is now established.

### Packet Tracer practice · Read a ping at three layers · 45:39–46:36

1. Connect two PCs to the same switch. Assign them 192.168.1.10/24 and 192.168.1.11/24.
2. Select **Simulation** mode and filter for ARP and ICMP. On the first PC, run `ping 192.168.1.11`. Step through any ARP exchange, then open the ICMP echo request.
3. In **OSI Model**, look for the destination IP address at Layer 3, the second PC’s MAC address at Layer 2 and the outgoing interface at Layer 1. ICMP runs directly over IP, so this ping has no TCP or UDP port numbers.

## Class 11 — Encapsulation, ports and sockets · 29 December 2026

- **11:32–15:47 — Encapsulation.** TCP adds a header to application data to form a segment. IP wraps the segment in a packet. Ethernet adds a header and trailer to form a frame, which travels over the link as bits. The receiver removes these layers in reverse order.
- **21:41–24:14 — TCP and UDP.** TCP uses sequence numbers and acknowledgments to track delivery and retransmit missing data. Its header is at least 20 bytes. UDP has an 8-byte header and leaves any recovery of lost data to the application.
- **29:08–32:32 — Three kinds of addresses.** The destination MAC address identifies the next receiver on the local Ethernet link. The destination IP address identifies the host the packet is headed to. The destination port helps that host deliver the data to the right application.
- **29:49 — Class resource.** A student shared a [Google Drive folder of earlier recordings](https://drive.google.com/drive/folders/1lovn3k_KmjNd_abIck12gRnjdeKhMBf5?usp=sharing). The chat says the 3 December recording is missing.

### Worked example · How does a reply reach the right connection?

**1:18:49 and 1:24:32–1:25:11** — A student asked whether browser tabs using the same server share a socket. Suppose one laptop opens two TCP connections to the same HTTPS server.

| Connection | Client IP and port | Server IP and port |
| --- | --- | --- |
| A | `192.0.2.10:50964` | `198.51.100.20:443` |
| B | `192.0.2.10:50965` | `198.51.100.20:443` |

For a reply on connection A, the server sends from port **443** to port **50964**. A reply on B goes to **50965**. The operating system uses both IP addresses and both port numbers to identify each TCP connection. A browser can also reuse one connection across tabs, so counting tabs won’t tell you how many connections are open.

## Class 12 — IP addressing, MAC addresses and DHCP · 31 December 2026

- **23:31–25:15 — Network and host.** An IP prefix identifies the network. The remaining bits identify a host on that network. For example, with a /24 prefix, 192.168.0.2 and 192.168.0.3 share the first 24 bits.
- **27:00–28:50 and 36:28–37:53 — Following a packet.** A ping tests whether a destination answers. A route trace shows the routers that respond along the way. Each router uses the destination IP address to choose the next hop.
- **1:16:45–1:21:51 — Finding a MAC address.** On Windows, run `ipconfig /all` and look for **Physical Address** under the active adapter. An Ethernet MAC address normally has six pairs of hexadecimal digits. A vendor lookup can identify the organization assigned a prefix. A randomized Wi-Fi address may give no useful match.
- **1:22:26–1:25:28 — Automatic configuration.** DHCP can lease an IPv4 address to a device and provide its subnet mask, default gateway and DNS servers.
- **1:34:56–1:35:52 — The physical layer.** Copper carries electrical signals, fiber carries light and wireless networks use radio waves.

### Worked example · Which address does the switch use?

**1:29:00–1:32:27** — A laptop at `192.168.0.2/24` uses `192.168.0.1` as its default gateway.

| Destination | Destination IP in the packet | Destination MAC in the first frame |
| --- | --- | --- |
| Printer on the same LAN | `192.168.0.3` | Printer’s MAC |
| Server on another network | `203.0.113.10` | Gateway’s LAN MAC |

The switch looks up the frame’s destination MAC in its table. For the remote server, the gateway receives the frame, checks the packet’s destination IP and builds a new frame for the next link.
