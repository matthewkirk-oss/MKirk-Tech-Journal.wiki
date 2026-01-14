1. Application (Layer 7)
    - It's the closest to end-user, provides network right to the apps.
    - Protocols: HTTP/HTTPS, FTP, SMTP, POP3, IMAP, DNS, DHCP, SNMP, Telnet.
    - Data unit: APDU stands for Application Protocol Data Unit.
    - Key functions: file transfer, e-mail, web browsing, directory lookup, API endpoints.
2. Presentation (Layer 6)
    - Syntax and semantics of data translation, encryption, and compression.
    - Standards: JPEG, GIF, TLS/SSL, ASCII, EBCDIC, MPEG.
    - Key Functions: character encoding, data compression, encryption/decryption.
    - Data unit: PPDU.
3. Session (Layer 5)
    - "Does session stuff"
    - Establishes, Manages, terminates "sessions" between apps.
    - Protocols: NetBIOS, SQL, RPC, AppleTalk Session, PPTP.
    - Data Unit: SPDU.
    - Key functions: dialog control, checkpointing, recovery, token management.
4. Transmission or Transport (Layer 4)
    - End-to-end delivery, error recovery, segmentation, flow & congestion control.
    - Protocols: TCP, UDP, SCTP, DCCP
    - Data unit: Segment (TCP) / Datagram (UDP).
    - Key fields/concepts: Port numbers (16-bit, 0-65535), socket = IP+port, 3-way handshake, sliding window, MSS, RTT, buffering, multiplexing.
5. Network (Layer 3)
    - Logical addressing & best effort global delivery; routing, fragmentation, TTL.
    - Protocols: IPv4/IPv6, ICMP. ARP.RARP, OSPF, EIGRP, BGP, RIP, IPSec, IGMP.
    - Data Unit: Packet
    - Key devices: Routers, Switches, firewalls.
    - Key concepts: subnetting, CIDIR, VLSM, NAT, PAT, default gateway, routing table, metric, hop count, administrative distance.
6. Data Link (Layer 2)
    - Node-to-node delivery on the same LAN, Handles MAC, error detection, LLC
    - Sublayers: LLC (Logical Link Control 802.2) and MAC (Media Access Control 802.3/802.11).
    - Protocols: Ethernet (802.3). Wi-Fi (802.11), PPP, HDLC, Frame Relay, ATM, STP.
    - Data Unit: Frame
    - Key Hardware: Switches, Bridges, NIC
    - Key concepts: MAC address, ARP table, VLAN, CSMA/CD, full duplex switching, FCS/CRC, MTU.
7. Physical (Layer 1)
    - Electrical/optical bits over medium voltage, radio frequencies, and light pulses
    - Standards: Ethernet 10.100/1000Base-T, 1000Base-SX/LX, 802.11a/b/g/n/ac/ax, RS-232, DSL, SONET, DWDM.
    - Data unit: Bits.
    - Key Hardware: Hub, repeater, media, connectors, NIC transceiver.
    - Key Specs: Bandwidth (Bps) Attenuation, crosstalk, noise, encoding, full/half duplex, auto-negotiation. 
