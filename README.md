# Network Traffic Analysis Using Wireshark

## Objective
To capture and analyze network traffic using Wireshark in order to understand common protocols and observe communication patterns on a local system.

## Tools Used
- Wireshark
- Windows OS

## Methodology

### 1. Packet Capture
Wireshark was installed on Windows and packet capture was started on the active Wi-Fi interface.

### 2. Traffic Generation
Normal browsing activity was performed in order to generate packets for analysis.

### 3. Protocol Filtering
Captured traffic was filtered and analyzed using the following protocol filters:
- DNS
- TCP
- TLS

### 4. Packet Inspection
Individual packets were selected to inspect details such as:
- source address
- destination address
- protocol
- packet length
- packet contents

## Observations

### DNS Analysis
DNS packets were observed resolving domain names into IP addresses. This showed how systems query domain information before connecting to websites.

### TCP Analysis
TCP packets were observed as part of normal communication between the local system and remote servers. This demonstrated reliable transport-layer communication.

### TLS Analysis
TLS packets were identified, indicating encrypted communication with websites and online services. This reflects the use of secure web protocols in modern traffic.

### Packet Details
Detailed packet inspection showed information such as source IP, destination IP, transport protocol, and packet structure.

## Findings
- Network traffic can be captured and analyzed in real time using Wireshark
- DNS, TCP, and TLS are commonly observed in normal web activity
- Packet inspection helps in understanding communication flow and protocol behavior
- Traffic analysis can be useful for identifying suspicious or unusual network activity

## Conclusion
This project demonstrated the basic process of network traffic capture, filtering, and protocol analysis using Wireshark. It helped in understanding how common protocols appear in real traffic and how packet-level inspection supports cybersecurity analysis.

## Screenshots
- `live-capture.png`
- `dns-filter.png`
- `tcp-filter.png`
- `tls-filter.png`
- `packet-details.png`