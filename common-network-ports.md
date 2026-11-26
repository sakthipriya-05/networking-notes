# Common Network Ports Cheat Sheet

## What is a Port?
A port is a logical communication endpoint used by network services to send and receive data.

## Common Network Ports

| Port | Protocol | Service | Purpose |
|---:|---|---|---|
| 20, 21 | TCP | FTP | File Transfer |
| 22 | TCP | SSH | Secure remote access |
| 23 | TCP | Telnet | Remote access (unencrypted) |
| 25 | TCP | SMTP | Sending emails |
| 53 | TCP/UDP | DNS | Domain name resolution |
| 67, 68 | UDP | DHCP | Automatic IP assignment |
| 69 | UDP | TFTP | Simple file transfer |
| 80 | TCP | HTTP | Web browsing |
| 110 | TCP | POP3 | Receiving emails |
| 123 | UDP | NTP | Time synchronization |
| 143 | TCP | IMAP | Email access |
| 161, 162 | UDP | SNMP | Network monitoring |
| 443 | TCP | HTTPS | Secure web browsing |
| 445 | TCP | SMB | File and printer sharing |
| 587 | TCP | SMTP | Email submission |
| 3389 | TCP/UDP | RDP | Remote Desktop |

## Important Notes
- TCP: Connection-oriented communication.
- UDP: Connectionless communication.
- DNS translates domain names into IP addresses.
- DHCP automatically assigns IP addresses.
- HTTPS uses encryption to secure web communication.

## Learning Resource
- Professor Messer
- TryHackMe – DNS in Detail

Created as part of my Cybersecurity Networking Fundamentals learning.
