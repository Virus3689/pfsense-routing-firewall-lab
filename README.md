# pfSense Routing and Firewall Lab

A small virtual networking lab using pfSense to route traffic, separate two private networks, and control traffic with a firewall rule. I verified the connection with netcat and observed it in Wireshark.

## What I practiced

- Installing pfSense in VMware Workstation
- Setting up WAN, LAN, and OPT1 interfaces
- Using DHCP for client addressing
- Separating LAN and OPT1 into different IPv4 subnets
- Adding a firewall rule for TCP port 4444
- Testing a connection with netcat and inspecting it in Wireshark

## Lab topology

```mermaid
flowchart LR
    Internet((Internet)) --- NAT[VMware NAT]
    NAT --- WAN[pfSense WAN]
    WAN --- FW[pfSense firewall/router]
    FW --- LAN[LAN: 192.168.1.0/24]
    FW --- OPT[OPT1: 192.168.2.0/24]
    LAN --- Kali[Kali Linux: 192.168.1.100]
    OPT --- Ubuntu[Ubuntu: 192.168.2.100]
```

The LAN and OPT1 networks were separate VMware LAN segments. WAN received its address through VMware NAT.

## Configuration summary

| Component | Configuration |
|---|---|
| pfSense LAN | `192.168.1.1/24` |
| pfSense OPT1 | `192.168.2.1/24` |
| LAN client | Kali Linux, `192.168.1.100` |
| OPT1 client | Ubuntu, `192.168.2.100` |
| Firewall rule | Pass TCP from OPT1 subnets to LAN subnets, destination port `4444` |

## Verification

First, Kali and Ubuntu communicated while connected to the same LAN segment using netcat. Then Ubuntu was moved to OPT1. I started a netcat listener on Kali at TCP port `4444` and connected from Ubuntu to Kali. The message arrived successfully across the two subnets.

In Wireshark, I used the display filter `tcp.port == 4444`. The capture showed the TCP connection setup, the message data, and the acknowledgement. An earlier attempt was refused while the listener was not running; the later connection succeeded once the listener was started.

## Screenshots and evidence

Add selected screenshots here after checking that they show only lab information and do not reveal personal details. A filtered Wireshark screenshot is usually clearer than publishing an unreviewed full capture file.

## Tools

- VMware Workstation
- pfSense Community Edition
- Kali Linux
- Ubuntu
- netcat
- Wireshark

## Notes

This was a course lab in an isolated virtual environment. The configuration is for learning and is not a production firewall design. No VLANs were configured; the networks were separated with distinct pfSense interfaces and VMware LAN segments.
