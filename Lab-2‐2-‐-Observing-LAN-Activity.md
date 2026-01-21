# Tech Journal Entry

**Lab Date:** 1/21/2026 
**Lab Title:** Observing Traffic in a Simple LAN
**Lab Objective:** Understand the role of MAC addresses in LAN communication, observe ARP communication, and introduce basic features of Wireshark and traffic analysis.

## Summary
In this lab, I observed ICMP ping requests and responses between my workstation and the default gateway using Wireshark. I recorded the MAC addresses involved in the communication and analyzed ARP traffic.

## Commands and Instructions
- `ipconfig /all` - Command to find Default Gateway
- `ping 172.19.64.1` - Command to ping Default Gateway
- `arp -d *` - Command to clear ARP cache
- `icmp` - Wireshark Filter for ICMP
- `arp` - Wireshark Filter for ARP

## Problems and Troubleshooting
- **Issues:** Encountered "request timed out" messages during the ping test.
<img width="1100" height="201" alt="Screenshot 2026-01-21 125157" src="https://github.com/user-attachments/assets/f4a855a8-871f-4aef-88fa-13197f9ae920" />

- **Troubleshooting Steps:**
  - Checked physical connections.
  - Ensured the default gateway was reachable.
  - Verified that no firewall was blocking ICMP packets.

## Observations and Analysis
- **ARP Request:**
  - Sender MAC: `78:46:5c:91:57:89` (workstation NIC)
  - Target MAC: `00:00:00:00:00:00` (unknown)
  - Sender IP: `172.19.95.212`
  - Target IP: `172.19.64.1`

- **ARP Reply:**
  - Sender MAC: `00:00:5e:00:01:86` (gateway NIC)
  - Sender IP: `172.19.64.1`
  - Target MAC: `78:46:5c:91:57:89` (workstation NIC)
  - Target IP: `172.19.95.212`

- **ICMP Echo (ping) Request after ARP:**
  - Source MAC: `78:46:5c:91:57:89` (workstation NIC)
  - Destination MAC: `00:00:5e:00:01:86` (gateway NIC)

## Reflection
- **Understanding  MAC Addresses:** MAC addresses are crucial for local network communication as they uniquely identify network interfaces. The ARP process dynamically maps IP addresses to MAC addresses.
- **Experience with Wireshark:** Wireshark is a powerful tool for network analysis, allowing detailed inspection of network traffic and protocols.
- **Learning Points:** The lab reinforced the importance of ARP in LAN communication and provided hands-on experience with Wireshark for traffic analysis.

## Next Steps
- Further explore Wireshark features.
- Practice analyzing different network protocols.
- Consider setting up a controlled lab environment for more in-depth network analysis.