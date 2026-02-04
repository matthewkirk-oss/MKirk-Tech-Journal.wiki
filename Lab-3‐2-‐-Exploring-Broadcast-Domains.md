# Networking Lab: Broadcast Domains & ARP

&gt; **Lab Date:** [Insert Date]  
&gt; **Student:** [Your Name]  
&gt; **Note:** I was unable to attend class for Part III of this lab. My apologies for the incomplete work.

---

## What This Lab Was About (In Plain English)

This lab helped me understand how computers talk to each other on a network. Specifically:
- How your computer finds other devices on the same network (ARP)
- Why you can't just "talk" directly to computers on the internet
- How your router/gateway acts like a "post office" for messages going outside your local area

**Key takeaway:** MAC addresses only work *within* your local network. To reach the internet, your messages go through a gateway, and the MAC addresses change at every stop.

---

## Part I: Pinging Google (8.8.8.8)

### What I Did
I opened Wireshark to watch my network traffic, then pinged Google's public DNS server (8.8.8.8). This let me see what actually happens when my computer tries to reach the internet.

### What I Found

| Field | Value | What It Means |
|-------|-------|---------------|
| **Source MAC** | `4c:6d:6b:1a:df:3c` | My **gateway's** MAC address (a Juniper router) |
| **Destination MAC** | `78:46:5c:91:57:89` | **My computer's** MAC address |
| **Source IP** | `8.8.8.8` | Google's DNS server (the actual sender) |
| **Destination IP** | `172.19.95.212` | My computer's IP address |

### The "Wait, What?" Moment

**Q: Is that source MAC address Google's MAC?**  
**A: Nope!** Here's the thing: Google is on the other side of the world. I can't reach their MAC address directly because MAC addresses only work on *local* networks (like your house or classroom).

Instead, my computer sent the message to my **default gateway** (the router with MAC `4c:6d:6b:1a:df:3c`). The gateway then forwards it to Google. When Google replies, the gateway receives it and passes it back to me.

**Think of it like this:**  
- **MAC addresses** = House addresses on your street (local only)  
- **IP addresses** = Full mailing addresses (works everywhere)  
- **Gateway** = Your local post office that knows how to get mail to other cities

---

## Part II: Trying to Ping the Instructor's Computer

### What I Did
I tried to ping the instructor's IP address (`192.168.1.100`) from the lab instructions.

### What Happened
The ping **timed out** (no response). But I still captured interesting traffic in Wireshark!

### What I Found

| Field | Value | What It Means |
|-------|-------|---------------|
| **Source MAC** | `78:46:5c:91:57:89` | My computer |
| **Destination MAC** | `00:00:5e:00:01:86` | My **gateway** (VRRP virtual router) |

### Why This Actually Makes Sense

I realized I'm in a **different classroom** than the one in the instructions (Ireland 017). My computer is on the `172.19.x.x` network, but `192.168.1.100` is on the `192.168.1.x` network.

**What my computer did:**
1. Saw that `192.168.1.100` starts with `192.168` (different from my `172.19`)
2. Said "That's not on my street, I need to send this to the post office"
3. Sent the ping to my gateway (`00:00:5e:00:01:86`) instead of trying to find the instructor's MAC directly

**Why it timed out:**
- The gateway probably couldn't route to that specific network, or
- The instructor's computer blocked the ping, or  
- I'm literally in the wrong building for that IP address!

**The lesson:** Even though the ping "failed," it perfectly demonstrated how computers use gateways to reach other networks. My computer behaved correctly—it knew it couldn't reach `192.168.1.100` directly.

---

## Part III: Capture Both Sides of a Ping

**Status:** *Not completed*  
**Reason:** I was unable to attend class on the day this portion was conducted. I apologize for missing this collaborative exercise.

**What I would have learned:**
- How MAC addresses look the same when both computers are on the same LAN
- That within a broadcast domain, devices talk directly to each other without needing a gateway
- How to compare Wireshark captures from two different machines

---

## Key Terms I Learned

| Term | Simple Definition |
|------|-------------------|
| **MAC Address** | A unique hardware address burned into your network card. Only works on your local network (like a house number on your street). |
| **IP Address** | A logical address assigned to your computer. Works across the entire internet (like your full mailing address). |
| **Gateway** | The "exit door" of your local network. Any traffic going outside your local area goes through here first. |
| **Broadcast Domain** | The area where devices can find each other without a router. Usually one subnet (like your classroom). |
| **ARP** | Address Resolution Protocol. How your computer asks "Who has this IP address? Tell me your MAC!" |
| **VRRP/HSRP** | Protocols that let multiple routers share a virtual MAC address. If one router dies, another takes over instantly. |

---

## Troubleshooting Notes

| Problem | Solution |
|---------|----------|
| Wireshark captured nothing | Run Wireshark as Administrator and select the correct active interface (look for the one with moving traffic bars) |
| Ping timed out | Check if target is on same subnet. Different subnet = goes through gateway. If gateway can't route there, check if you have the right IP address. |

---

## Commands Reference

```bash
# Check your IP address (Windows)
ipconfig

# Check your IP address (Linux/Mac)
ip addr
# or
ifconfig

# Test connectivity to another device
ping [IP_ADDRESS]

# Ping Google DNS (tests internet connectivity)
ping 8.8.8.8