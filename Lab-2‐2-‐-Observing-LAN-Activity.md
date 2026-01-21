# Tech Journal Entry

**Lab Date:** 1/21/2026 
**Lab 2-2:** Observing LAN Activity
**Lab Objective:** Understand the role of MAC addresses in LAN communication, observe ARP communication, and introduce basic features of Wireshark and traffic analysis.

## Summary
In this lab, I observed ICMP ping requests and responses between my workstation and the default gateway using Wireshark. I recorded the MAC addresses involved in the communication and analyzed ARP traffic.

## Commands that were helpful:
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
  - Made sure the default gateway was reachable.
  - Checked that no firewall was blocking ICMP packets.
  - I'm not sure why this happened but it didn't get in the way of understanding the assignment.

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
<img width="683" height="383" alt="Screenshot 2026-01-21 125842" src="https://github.com/user-attachments/assets/6a0404b7-9d2b-4bb6-b370-0f5aa0ab859a" />


- **ICMP Echo (ping) Request after ARP:**
  - Source MAC: `78:46:5c:91:57:89` (workstation NIC)
  - Destination MAC: `00:00:5e:00:01:86` (gateway NIC)
<img width="710" height="540" alt="Screenshot 2026-01-21 130541" src="https://github.com/user-attachments/assets/6435bcd9-c6ce-47df-aec4-32df0cf76a63" />


## Reflection
- **Understanding  MAC Addresses:** MAC addresses are crucial for local network communication as they uniquely identify network interfaces. The ARP process dynamically maps IP addresses to MAC addresses.
- **Experience with Wireshark:** Wireshark is a powerful tool for network monitoring, allowing detailed inspection of network traffic and protocols. I used Wireshark last semester but never understood how it really worked until doing this.
- **What I Learned:** The lab showed the importance of ARP in LAN communication and provided hands-on experience with Wireshark for traffic analysis. I learned a lot during this lab and I am more confident in a program I definitely wasn't before.

## Questions to consider:

1. What is a MAC address and what are its components?
    - A MAC address is a unique identifier assigned to network interfaces for communications on the physical network segment. It's made up of six pairs of hexadecimal digits, and includes a vendor-assigned portion and a unique serial number or the OUI which is the first 6 digits of the MAC Address.

2. How to get a MAC address.
    - Use the command ipconfig /all for Windows or ifconfig/ip a for Linux and MacOS to find the MAC address listed next to “Physical Address” or “ether.”

3. What is Wireshark and how to use it. 
    - Wireshark is a free network protocol analyzer that captures and displays live traffic from a selected interface. install it, pick the interface, click the shark fin button to start capturing, and apply display filters like “arp” to isolate traffic. You can observe each packet by clicking on them and expanding it's different components.

4. How to find a protocol in Whireshark.
    - Type the protocol name like arp, tcp, or dns in the display filter bar and press Enter to show only packets using that protocol.