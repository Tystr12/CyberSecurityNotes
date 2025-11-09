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
