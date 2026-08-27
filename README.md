# Isolated Web Server behind a Firewall Development Environment

## Project Overview
This project involves the creation of a small-scale virtual network designed to host a secure web server behind a dedicated firewall. The primary goal was to implement **Network Address Translation (NAT)** and **Port Forwarding** to allow external WAN traffic to access a private internal web server.

The lab provides hands-on experience with routing, DHCP, and firewall rule configuration in a controlled, isolated environment.

![Network diagram](network-diagram.png)
## Materials
* **VMware Workstation Pro**: used to create and manage the pfSense and Linux Mint virtual machines
* **pfSense** (1 CPU, 1 GB RAM): installed as the virtual router and firewall that handles DHCP, NAT, and port forwarding configurations.
* **Linux Mint** (2 CPUs 4 GB RAM): installed as the client operating system and hosted an Apache web server.
* **Host machine**: Windows 11 system used to run VMWare instances and access the webpage from the WAN.

## Network Topology
The architecture consists of a host machine acting as the external network (WAN) and a virtualized internal network (LAN) managed by pfSense.

### IP Addressing Scheme

| Interface   | Device                       | IP Address                  |
| ----------- | ---------------------------- | --------------------------- |
| WAN         | Host Machine / pfSense NIC 1 | `192.168.116.132` (via NAT) |
| LAN Gateway | pfSense NIC 2                | `172.31.1.1`                |
| LAN Client  | Linux Mint (Apache host)     | `172.31.1.100` (DHCP)       |

## Implementation Steps
### 1. Virtual Infrastructure Setup
- Configured **pfSense** with two network interface cards (NICs): one set to NAT for external access and one set to a **LAN Segment** for internal isolation.
- Configured **Linux Mint** with a NIC on the same LAN Segment as pfSense to ensure private communication with the router.

### 2. Network Services
- **DHCP**: Enabled on the pfSense LAN interface with a pool range of `172.32.1.100` to `172.32.1.105`.
- **Apache**: Installed and verified on the Linux VM, listening on the internal IP `172.32.1.100`.

### 3. Port Forwarding
To allow the host machine to reach the web server, a Port Forwarding rule was established.
![Port forwarding rule](screenshots/firewall-nat-rule.png)
- **Challenge**: Initial attempts to reach the server from the WAN failed.
- **Solution**: Enabled **NAT Reflection** mode and **Automatic Outbound NAT** within pfSense (System > Advanced > Firewall & NAT) to resolve routing issues.
