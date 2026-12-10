# CCNA class notes

The notes for Classes 1, 2, and 3 draw on the saved class chats. The Class 5 notes also draw on the automatic captions. Timestamps show elapsed time from the start of each recording.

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
