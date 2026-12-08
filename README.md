# CCNA class notes
Roman Urdu revision notes. Classes 1, 2 aur 3 ke liye source saved class chat hai. Class 5 ke liye chat aur automatic captions dono use hue hain. Timestamps recording ke shuru se hain.

## Class 1 — Orientation · 24 November 2026
- **17:49** — Students ne CCNA ke baad jobs ke bare mein poocha. Network administrator rozana connectivity, device configuration aur monitoring sambhalta hai. Network engineer network design aur implementation par bhi kaam karta hai.
- **31:08** — Certification renewal ka sawal utha. **1:22:21** par exam outline change hone ka sawal bhi aaya. Chat mein in sawalon ka verified jawab maujood nahi hai.
- **Class link · 26:16** — [WhatsApp group invite](https://chat.whatsapp.com/LaAxCMLtrDYEUbXfyI3vii).

## Class 2 — Introduction to networks · 26 November 2026
- **09:21** — Cisco Networking Academy enrollment par sawal aaya. Pichhli recordings ke liye chat mein Saylani LMS ka Classroom section bataya gaya.
- **56:57–1:06:08** — Internet par door ke networks bhi physical links se judte hain. Submarine fiber cables samandar ke neeche data le jati hain. Landing station par submarine cable zameeni network se milti hai.
- **Map exercise** — [Submarine Cable Map](https://www.submarinecablemap.com/) kholo. Pakistan ke paas koi landing point chuno, ek cable select karo aur dekho woh kin landing points ko jorti hai. Actual internet traffic ka route alag ho sakta hai.

## Class 3 — Networking quiz aur Packet Tracer · 1 December 2026
- **18:18** — Packet Tracer download par sawal aaya. Practice ke liye do PCs ek switch se joro. PCs ko 192.168.1.10/24 aur 192.168.1.11/24 do. Pehle PC se doosre ko ping karo.
- **22:38–25:41** — OSI Layer 2 par data ki unit **frame** hai. Switch destination MAC address se frame forward karta hai. Layer 3 par router IP packet forward karta hai. Layer 4 par TCP reliable delivery aur retransmission deta hai.
- **26:59 aur 43:09 — /26 example**. Address 192.168.10.130/26 diya hai. (1) Host bits = 32 − 26 = 6. (2) Har subnet mein 2⁶ = 64 addresses. (3) Last octet mein blocks 0, 64, 128 aur 192 se shuru hote hain. (4) 130 ka block 128–191 hai. (5) Network 192.168.10.128 aur broadcast 192.168.10.191 hai. Usable range **192.168.10.129–192.168.10.190**, kul **62 hosts**.
- **36:41–41:46** — Cisco IOS par `copy running-config startup-config` current configuration save karta hai. ARP local IPv4 next hop ka MAC address maloom karta hai. Classic STP ke learning state mein switch MAC addresses seekhta hai aur user frames ki forwarding abhi band rehti hai.
- **59:08–1:04:46** — DHCP client ko IP settings deta hai (UDP server port 67, client port 68). Cisco IOS par `show ip route` IPv4 routing table dikhata hai.
- **Class link · 07:12** — [WhatsApp group invite](https://chat.whatsapp.com/JbPM8d5bBC4D4xPR0Ncqgm).

## Class 5 — Message delivery aur network performance · 8 December 2026
- **Unicast, multicast, broadcast** — Ek PC se ek printer ko data bhejna unicast hai. Ek selected receiver group ko stream bhejna multicast hai. Local IPv4 network mein sab devices ko ARP request bhejna broadcast ki misaal hai.
- **Half aur full duplex** — Walkie-talkie mein dono taraf baat ho sakti hai magar ek waqt mein ek taraf se. Full-duplex Ethernet link mein dono endpoints ek saath send aur receive kar sakte hain.
- **Load balancing aur failover** — Do internet links hon to load balancing traffic dono par baant sakti hai. Failover mein pehla link down ho to doosra traffic sambhalta hai. Dono features alag configure ho sakte hain.
- **DHCP reservation** — Printer ke liye DHCP server par uski pehchan (aksar MAC address) ke saath IP reserve karo. Lease renew karne par server us printer ko reserved IP offer karta hai.
- **Latency aur QoS** — Latency data pohanchne ki deri hai. Video call mein delay mehsoos ho sakta hai chahe bandwidth achhi ho. Congestion ke waqt QoS voice traffic ko priority de sakti hai.
- **Class links** — [Wireless Network Watcher · 1:09:19](https://www.nirsoft.net/utils/wireless_network_watcher.html), [Submarine Cable Map · 1:18:22](https://www.submarinecablemap.com/), [Technical Viewpoint playlists · 1:49:29](https://www.youtube.com/@technicalviewpoint1903/playlists).
