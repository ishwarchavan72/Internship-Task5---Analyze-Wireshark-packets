# Wireshark Packet Capture & Analysis

## Description

Captured and analyzed live network traffic using Wireshark to identify three protocols (DNS, TCP, ARP). Includes `.pcap` file and brief findings.

## Steps Taken

1. Install wireshark.
2. Captured packets while browsing websites.
3. Applied filters for DNS, TCP, and ARP,UDP.

## Protocols Identified

1. DNS (UDP/53) – Resolves domain names to IP addresses.
   Example: Query for `www.google.com` → Response with IP `142.250.x.x`.
2. TCP – Reliable, connection-oriented protocol for data transfer.
   Example: TCP handshake (SYN, SYN-ACK, ACK) before HTTPS traffic.

3. ARP – Resolves IP addresses to MAC addresses on the local network.
   Example: "Who has 10.0.2.3? Tell 10.0.2.15"  
     10.0.2.3 is at 52:55:0a:00:02:03

4.UDP – Connectionless transport protocol used for fast data transfer.  
   Example: Used by DNS queries and some streaming services.

## Outcome

* Practiced packet capturing and filtering.
* Learned how to identify common network protocols.
