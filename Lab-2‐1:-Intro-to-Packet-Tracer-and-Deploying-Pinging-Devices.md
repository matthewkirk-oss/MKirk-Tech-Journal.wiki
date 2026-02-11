# Tech Journal Entry

**Lab Date:** 2/10/2026  
**Lab 2-1:** Intro to Packet Tracer and Deploying/Pinging Devices  
**Lab Objective:** Introduction to the Packet Tracer interface, deploying and cabling network devices, and testing connectivity with ping.

## Summary
In this lab, I deployed two 2960 switches and six PCs in Packet Tracer, cabled them together using Copper Straight-Through and Copper Cross-Over cables, configured IP addresses on two PCs, and successfully tested connectivity with a ping command.

## things I used:
- `ping 192.168.3.200` - Command to test connectivity from PC0 to PC1
- Device-Type Selection Box navigation - Hover to identify categories (top row) and specific devices (bottom row)
- Copper Straight-Through cable - For PC-to-switch connections
- Copper Cross-Over cable - For switch-to-switch connections
- Ctrl key shortcut - For deploying multiple devices without reselecting

## Problems and Troubleshooting
- **Issues:** This lab actually went really well and had no issues.

![Screenshot 1: Completed lab in Packet Tracer with name visible on workspace] 
<img width="687" height="484" alt="Screenshot 2026-02-10 193720" src="https://github.com/user-attachments/assets/9402c313-b8f9-4a20-8df8-6436ea30a294" />

## What I did
- **Device Simulation:**
  - Switches: Deployed two 2960 switches over Switch0 and Switch1 labels
  - PCs: Deployed six PCs over PC0-PC5 labels using Ctrl shortcut to duplicate them
  - These are cool, I found the details of what's actually possible is crazy.

- **Cabling Connections:**
  - PC0 FastEthernet0 → Switch0 FastEthernet0/1
  - PC1 FastEthernet0 → Switch0 FastEthernet0/2
  - PC2 FastEthernet0 → Switch0 FastEthernet0/3
  - PC3 FastEthernet0 → Switch1 FastEthernet0/1
  - PC4 FastEthernet0 → Switch1 FastEthernet0/2
  - PC5 FastEthernet0 → Switch1 FastEthernet0/3
  - Switch0 Gigabit0/1 → Switch1 Gigabit0/1 (Cross-Over cable)

- **IP Configuration:**
  - PC0: 192.168.3.100 / 255.255.255.0
  - PC1: 192.168.3.200 / 255.255.255.0

![Screenshot 2: PC0 terminal window showing successful ping of PC1]<img width="658" height="567" alt="Screenshot 2026-02-10 194103" src="https://github.com/user-attachments/assets/c1794ec4-9f1b-4587-867c-a0f7af399f48" />

## Reflection
- **Understanding Packet Tracer Interface:** The Device-Type Selection Box organizes equipment by category and specific model. Learning to navigate this efficiently speeds up network topology creation.
- **Experience with Cabling:** Different connection types require specific cables—Straight-Through for different device types (PC-to-switch), Cross-Over for similar devices (switch-to-switch). The visual feedback from link lights confirms proper connections.
- **What I Learned:** This lab established foundational skills in Packet Tracer that will be essential for future network simulations. I now understand how to build a basic LAN topology from scratch and verify connectivity.

## Questions to consider:

1. How do you deploy workstations and switches in Packet Tracer?
    - Select the appropriate category from the Device-Type Selection Box (End Devices for PCs, Switches for switches), choose the specific device from the Device-Specific Selection Box, then click on the workspace to place it. Use the Ctrl key to deploy multiple copies without reselecting the device.

2. How do you connect these devices with cables?
    - Click the Connections category, lightning bolt icon, select the appropriate cable type (Copper Straight-Through for PC-to-switch, Copper Cross-Over for switch-to-switch), click the first device and select the interface, then click the second device and select its interface.

3. How do you access the command-line terminal on a Packet Tracer PC?
    - Click on the PC, select the Desktop tab, then click the Command Prompt button to open a terminal window for entering commands like ping.