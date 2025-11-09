# Networking TryHackMe OSI

![alt text](image.png)

### OSI Model Summary

Reading about the ISO OSI model for the first time can be intimidating; however, it becomes easier as you progress in your study of networking protocols.  
To help with your studies, we have summarised the ISO OSI layers in the table below.

| Layer Number | Layer Name           | Main Function                                      | Example Protocols and Standards                   |
|---------------|----------------------|----------------------------------------------------|---------------------------------------------------|
| Layer 7       | Application layer    | Providing services and interfaces to applications  | HTTP, FTP, DNS, POP3, SMTP, IMAP                  |
| Layer 6       | Presentation layer   | Data encoding, encryption, and compression         | Unicode, MIME, JPEG, PNG, MPEG                    |
| Layer 5       | Session layer        | Establishing, maintaining, and synchronising sessions | NFS, RPC                                       |
| Layer 4       | Transport layer      | End-to-end communication and data segmentation     | UDP, TCP                                          |
| Layer 3       | Network layer        | Logical addressing and routing between networks    | IP, ICMP, IPSec                                   |
| Layer 2       | Data link layer      | Reliable data transfer between adjacent nodes      | Ethernet (802.3), WiFi (802.11)                   |
| Layer 1       | Physical layer       | Physical data transmission media                   | Electrical, optical, and wireless signals         |

Layer 7 - HTTP - Application Layer
Layer 6 - Unicode, JPEG, PNG - Presentation layer
Layer 5 - NFC, RPC, - Sesion layer
Layer 4 - UDP, TCP
Layer 3 - IP. ICMP, 
Layer 2 - Ethernet, Wifi
Layer 1 - Electrical, optical and wireless signals

Transport layer = segment TCP / datagram UDP
Network layer = packet
Data link = frame
 
telnet x.x.x.x 7 - echo port
telnet x.x.x.x 13 - daytime port

### DHCP
Dynamic Host Configuration Protocol
DCHP relies on UDP 
Server listens on port 67 and client sends from UDP port 68

#### DHCP follows 4 steps
### DORA
    1. Discover
    2. Offer
    3. Request
    4. Acknowledge

![alt text](image-2.png)

1. Client broadcastsa a DHCPDISCOVER message seeking the local DHCP server if one exists.
2. The server responds with a DHCPOFFER message with an IP address available for the client to accept.
3. The client respnds with a DHCPREQUEST message to indicate that it has accepted the offered IP.
4. The server responds with a DHCPACK message to confirm that the offered IP address is now assigned to this client.

### ARP: Bridging Layer 3 Addressing to Layer 2 Addressing

Layer 2 data link layer:
Ethernet IEEE 802.3
WIFI IEEE 802.11

Address Resolution Protocol - find the MAC address of another device on the Ethernet.

destination MAC in ARP request:
ff:ff:ff:ff:ff:ff

ARP Request ARP reply

### ICMP Internet Control Message Protocol
#### Two most popular commands

```bash
 ping 
 tracert
 ```

 ### Network Address Translation (NAT)
Only requires 1 external IP address for multiple devices. 

### DNS Domain Name System

DNS = Layer 7 application layer
* A record = the A record maps a hostname to one or more IPv4 addresses

### FTP File Transfer Protocol




### SMTP Simple Mail Transfer Protocol
to send email
port 25
### POP3 Post Office Protocol version 3

to retreive email 
port 110

### IMAP synchronizing e-mail
port 143
telnet 

### TLS Transport Layer Security

TLS ensures that no one can read or modify exhanged data.
HTTPS SMTPS POP3S, IMAPS

first step for every server or client:
obtain a signed TLS certificate. Server administrator creates a Certificate Signing Request (CSR) and submits it to a Certificate Authority (CA). The CA verifies the CSR and issues a digital certificate. Once the signed certificate is received, it can be used to identify the server or the client to others. Similar to recognizing stamps from authorities in the real world.
