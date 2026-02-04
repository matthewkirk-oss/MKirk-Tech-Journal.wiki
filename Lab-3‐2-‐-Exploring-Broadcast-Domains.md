# Tech Journal Entry

**Lab Date:** [Insert Date]  
**Lab:** Understanding Broadcast Domains on a Layer 2 LAN  
**Lab Objective:** Observe ARP and layer 2 broadcasts, understand limitations of layer 2 LANs, introduce the need for routing to connect LANs, and observe how layer 2 headers change as packets cross from one LAN to another.

## Summary
In this lab, I captured network traffic using Wireshark to see how my computer communicates with remote networks. I pinged Google's DNS server to observe how MAC addresses work when sending traffic outside my local network. I also attempted to ping an instructor's computer in a different subnet to see how my PC handles traffic destined for other networks.

## Commands that were helpful:
- `ping 8.8.8.8` - Command to ping Google Public DNS
- `ping 192.168.1.100` - Command attempted to ping instructor IP
- `icmp` - Wireshark Filter for ICMP traffic
- `ipconfig` - Command to find my IP address

## Problems and Troubleshooting
- **Issues:** Wireshark captured nothing on first attempt. Also encountered "request timed out" when pinging the instructor IP.

- **Troubleshooting Steps:**
  - Restarted Wireshark with administrative privileges
  - Selected the correct active interface with traffic
  - Realized the instructor IP was for a different classroom (Ireland 017) and I am in a different room with a different subnet
  - The timeout actually demonstrated correct routing behavior - my PC sent the packet to the gateway instead of trying to reach the remote IP directly

## Observations and Analysis

**ICMP Echo Reply from Google (8.8.8.8):**
- Source MAC: `4c:6d:6b:1a:df:3c` (Juniper gateway NIC - not Google!)
- Destination MAC: `78:46:5c:91:57:89` (my workstation NIC)
- Source IP: `8.8.8.8` (Google's actual IP address)
- Destination IP: `172.19.95.212` (my workstation IP)

**Analysis:** The source MAC is not Google's MAC address because Google is on a remote network. My computer cannot reach Google directly at Layer 2. Instead, the packet came from my default gateway's MAC address. The gateway received the reply from Google and forwarded it to me. This shows that MAC addresses are local-only and change at every network hop, while IP addresses stay the same end-to-end.

**Ping Attempt to Instructor (192.168.1.100):**
- Source MAC: `78:46:5c:91:57:89` (my workstation NIC)
- Destination MAC: `00:00:5e:00:01:86` (gateway VRRP virtual router)
- Result: Request timed out (no reply received)

**Analysis:** Even though the ping failed, it demonstrated correct behavior. My computer recognized that 192.168.1.100 is on a different subnet (192.168.1.x vs my 172.19.95.x). Instead of trying to ARP for the instructor's MAC directly, it sent the frame to the default gateway MAC address. The gateway either could not route to that network or the instructor PC was unreachable.

## Reflection
- **Understanding Broadcast Domains:** I learned that MAC addresses only work within a single broadcast domain (local network). When traffic needs to go to another network, it must go through a router/gateway. The MAC address in the frame is always the next hop, not the final destination.
- **Experience with Wireshark:** I am getting more comfortable using display filters to find specific traffic. I can now identify Ethernet headers and understand what the source and destination MAC addresses represent in different contexts.
- **What I Learned:** This lab showed me the difference between Layer 2 (MAC) and Layer 3 (IP) addressing. I now understand why we need routers - they bridge different broadcast domains. The "failed" ping to the instructor actually taught me more than a successful one would have because I could see my PC making the right decision to use the gateway.

## Part III Note
I was unable to complete Part III (capturing both sides of a ping with a partner) because I could not attend class on the day this portion was conducted. I apologize for missing this collaborative exercise. I understand this part would have shown me how MAC addresses remain the same when both devices are on the same LAN, demonstrating direct Layer 2 communication without needing a gateway.

## Questions to consider:

1. **What is the difference between a MAC address and an IP address?**
    - A MAC address is a hardware address that only works on your local network (like a house number on your street). An IP address is a logical address that works across the entire internet (like your full mailing address with city and zip code). MAC addresses change at every router hop, but IP addresses stay the same from source to destination.

2. **Why can't you reach Google's MAC address directly?**
    - Google is on a different network segment. MAC addresses are not routable - they only have meaning on the local broadcast domain. To reach Google, your traffic must go through your default gateway, which is why the destination MAC on your outbound packet is the gateway, not Google. The gateway then handles getting your packet to the next network.

3. **What happens when you try to ping an IP on a different subnet?**
    - Your computer checks the destination IP against its own subnet mask. If it determines the target is on a different network, it does not try to ARP for that IP directly. Instead, it sends the packet to the default gateway's MAC address. The gateway is responsible for forwarding the packet toward its destination. This is why my ping to 192.168.1.100 showed a destination MAC of the gateway, not the instructor's MAC.

4. **How do you identify if a MAC address belongs to a gateway?**
    - Look at the destination MAC when sending traffic to a remote IP. If the destination MAC is not the target device's MAC (which you wouldn't know anyway for remote networks), but rather your gateway's MAC, that confirms the traffic is being routed. In my case, the gateway MAC `00:00:5e:00:01:86` is a VRRP virtual MAC address, which is used for router redundancy.