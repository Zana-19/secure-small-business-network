# Secure Small Business Network Infrastructure
A secure, segmented network for a small business, designed and implemented in Cisco Packet Tracer.
The project builds a structured network that supports several departments while keeping access controlled and traffic between segments efficient.
## Topology
![Network topology](topology.png)
The network has one router, two switches, four departments (Administration, Finance, Human Resources, IT) and a separate wireless guest network with its own access point.
## What I built
- Six VLANs for departmental separation
- 802.1Q trunking between the switches and the router
- Inter-VLAN routing using router-on-a-stick
- Access Control Lists (ACLs), including isolation of the guest network
- SSH for secure remote administration
- Switch port security
- Internal DNS and HTTP services
- Connectivity testing between segments
## VLAN plan
| VLAN ID | Name | Used for | Subnet |
|---|---|---|---|
| [10] | Administration | 192.168.10.0/27 |
| [20] | Finance | 192.168.10.32/27 |
| [30] | HR | 192.168.10.64/27 |
| [40] | IT | 192.168.10.96/27 |
| [50] | Servers | 192.168.10.128/27 |
| [60] | Guests | 192.168.10.160/27 |
## Addressing
[IP scheme, e.g. 192.168.10.0/24 per VLAN, with the router sub-interface as the gateway.]
| Device | Interface | IP address | Subnet mask |
|---|---|---|---|
| [Router] | [G0/0.10] | [x.x.x.x] | [255.255.255.0] |
| [DNS / web server] | [NIC] | [x.x.x.x] | [255.255.255.0] |
## Security measures
- **Segmentation:** departments are separated into VLANs.
- **ACLs:** [what is allowed and blocked, e.g. guest cannot reach internal VLANs].
- **SSH:** [version and where it is enabled]. [Telnet disabled if true.]
- **Port security:** [e.g. sticky MAC, maximum devices, violation mode].
- **Unused ports:** [shut down, if you did this].
## Testing
| Test | Expected | Result |
|---|---|---|
| [PC in Admin pings PC in Finance] | [allowed / blocked] | [pass] |
| [Guest PC pings internal PC] | [blocked] | [pass] |
| [SSH to the router from IT] | [works] | [pass] |
| [Open the internal web page by name] | [works] | [pass] |
## How to open the project
1. Install Cisco Packet Tracer.
2. Download SmallBusinessNetwork.pkt from this repository.
3. Open it in Packet Tracer and run the tests above.
## Tools and concepts
Cisco Packet Tracer, VLAN configuration and segmentation, IPv4 addressing and subnetting, inter-VLAN routing, router-on-a-stick, ACLs, SSH, switch port security, network troubleshooting and testing.
## What I learned
This project helped me develop a practical understanding of network engineering and network security. I learned how to design and configure a small-business network, implement VLANs for departmental segmentation, configure inter-VLAN routing and apply security controls such as ACLs, SSH and port security.
I also developed my troubleshooting skills by testing network connectivity, identifying configuration issues and verifying that security restrictions worked as intended.
Most importantly, I learned how different networking technologies work together to create a functional and secure network infrastructure. It allowed me to apply theoretical knowledge from my degree to a practical networking scenario.
## Author
Makhosazana Mthembu, BSc IT (Security and Network Engineering), Eduvos. [Portfolio link] | [LinkedIn link]
