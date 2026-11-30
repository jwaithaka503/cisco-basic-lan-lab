# cisco-basic-lan-lab
Beginner Cisco Packet Tracer lab demonstrating basic LAN connectivity, static IPv4 addressing, switching, and connectivity testing.
# Cisco Basic LAN Lab – Packet Tracer

## Project Overview

This project demonstrates the creation and configuration of a basic Local Area Network (LAN) using Cisco Packet Tracer.

The network consists of three end devices connected through a Cisco Catalyst 2960 switch. Each computer was assigned a static IPv4 address within the same subnet to establish local network communication.

The purpose of this lab was to gain practical experience with network device connectivity, IPv4 addressing, subnet masks, switching, and basic network troubleshooting.

## Objectives

- Build a basic LAN using Cisco Packet Tracer.
- Connect three PCs to a Cisco switch.
- Configure static IPv4 addresses.
- Understand the purpose of subnet masks.
- Test connectivity between network devices.
- Explore ARP and MAC address tables.
- Practice basic network troubleshooting.

## Network Topology

The network consists of:

- 3 PCs
- 1 Cisco 2960 switch
- 3 Copper Straight-Through Ethernet cables

All three computers are connected to the switch and belong to the same IP subnet.

## Network Diagram

Insert a screenshot of the network topology here.

![Network Topology](screenshots/network-topology.png)

## IP Addressing Scheme

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |
| PC2 | 192.168.1.12 | 255.255.255.0 |

**Network Address:** 192.168.1.0/24

**Default Gateway:** Not configured

**DNS Server:** Not configured

All devices were assigned static IP addresses within the same subnet. A default gateway was not required for communication between the devices in this lab because they were communicating within the same local network.

## Equipment and Tools

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switch
- Three end devices (PCs)
- Copper Straight-Through Ethernet cables

## Step-by-Step Implementation

### Step 1: Create the Network Topology

1. Open Cisco Packet Tracer.
2. Add three PCs to the workspace.
3. Add a Cisco 2960 switch.
4. Arrange the devices to create a basic LAN topology.

### Step 2: Connect the Devices

Using Copper Straight-Through cables, connect each PC to the switch.

| Device | Interface | Switch Interface |
|---|---|---|
| PC0 | FastEthernet0 | FastEthernet0/1 |
| PC1 | FastEthernet0 | FastEthernet0/2 |
| PC2 | FastEthernet0 | FastEthernet0/3 |

Allow the switch to initialize and verify that the connected interfaces become operational.

### Step 3: Configure IPv4 Addresses

Configure each PC through the Desktop tab and IP Configuration interface.

Assign the following static IP addresses:

- PC0: 192.168.1.10
- PC1: 192.168.1.11
- PC2: 192.168.1.12

Configure the subnet mask for each PC as:

`255.255.255.0`

No default gateway or DNS server was required for this lab.

### Step 4: Verify IP Configuration

On each PC:

1. Open the Desktop tab.
2. Open Command Prompt.
3. Run:

```bash
ipconfig
```

4. Verify that the IP address and subnet mask match the assigned configuration.

### Step 5: Test Network Connectivity

Use the `ping` command to test connectivity between the computers.

From PC0:

```bash
ping 192.168.1.11
```

Test connectivity to PC2:

```bash
ping 192.168.1.12
```

From PC1:

```bash
ping 192.168.1.12
```

Successful ping responses indicate that the devices are communicating over the local network.

### Step 6: Examine the ARP Table

From the PC Command Prompt, run:

```bash
arp -a
```

The ARP table displays learned mappings between IPv4 addresses and MAC addresses.

This helps illustrate how devices identify other devices on the local network.

### Step 7: Examine the Switch MAC Address Table

Access the switch CLI.

Enter:

```bash
enable
```

Then run:

```bash
show mac address-table
```

This command displays the MAC addresses learned by the switch and the interfaces associated with those addresses.

It demonstrates how a switch learns device MAC addresses to forward Ethernet frames.

### Step 8: Perform Troubleshooting Exercises

During the lab, test network behavior by changing device configurations.

Examples:

- Change a PC's IP address while keeping it within the same subnet.
- Modify a subnet mask and observe the effects.
- Assign a PC an IP address from a different subnet.
- Test connectivity after changing addressing configurations.

Use the `ping`, `ipconfig`, and `arp -a` commands to investigate connectivity and addressing issues.

Document the observed behavior and any troubleshooting steps performed.

## Commands Used

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IP configuration information |
| `ping` | Tests connectivity between devices |
| `arp -a` | Displays the ARP table |
| `show mac address-table` | Displays MAC addresses learned by the switch |

## Key Concepts Learned

- Local Area Networks (LANs)
- Ethernet connectivity
- Cisco switches
- IPv4 addressing
- Subnet masks
- Static IP address configuration
- MAC addresses
- Address Resolution Protocol (ARP)
- ICMP and ping
- Basic network troubleshooting

## Lessons Learned

This lab provided practical experience building a small LAN and configuring end devices to communicate through a Cisco switch.

I learned how static IP addresses and subnet masks allow devices to communicate within the same subnet, how switches learn MAC addresses, and how tools such as ping and ARP can be used to investigate network connectivity.

I also gained experience modifying network configurations and observing how addressing changes affect connectivity.

## Project Files

- `basic-lan.pkt` – Cisco Packet Tracer network simulation.
- `screenshots/` – Screenshots documenting the topology and testing.

## Future Improvements

Future labs will expand on this network by introducing:

- Router configuration.
- Multiple subnets.
- DHCP.
- VLANs.
- Inter-VLAN routing.
- Wireless networking.
- Network security.
- More advanced troubleshooting scenarios.

---

**Lab Status:** Completed

**Software:** Cisco Packet Tracer
