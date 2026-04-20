# IDS Deployment and Packet Analysis Lab

## Overview

This project is a hands-on network monitoring and packet analysis lab built using Kali Linux, a Windows 11 virtual machine, Nmap, and Wireshark. I created this lab to understand how reconnaissance traffic looks on the network and how packet captures can be used to study attacker behavior in a controlled environment.

The main goal of the lab was to place two systems on the same internal VirtualBox network, verify communication between them, generate scanning traffic from Kali to the Windows endpoint, and capture that traffic in Wireshark for packet-level analysis.

This project helped me understand how network traffic behaves during basic reconnaissance and how defenders can inspect packets to identify patterns such as ICMP communication, ARP traffic, and TCP SYN scanning activity.

---

## Why I Built This Project

I built this project to get practical experience with network traffic analysis and attacker reconnaissance techniques. In many SOC and blue team roles, analysts need to investigate suspicious traffic, review packet captures, and understand what scans and probes look like on the network.

Rather than only reading about Nmap or Wireshark, I wanted to build a working lab where I could generate the traffic myself, observe how the target responded, and study the packets in detail.

This project gave me a better understanding of how scanning works at the packet level and how a defender can use packet analysis to identify suspicious behavior.

---

## What This Project Demonstrates

This lab demonstrates how to:

- build a small internal network lab in VirtualBox
- connect Kali Linux and Windows on the same isolated network
- assign static IP addresses for direct communication
- verify host connectivity with ICMP ping
- generate reconnaissance traffic using Nmap
- capture live traffic in Wireshark
- inspect packet-level details such as source IP, destination IP, protocol, and TCP flags
- document packet analysis findings in a professional GitHub project

---

## Tools Used

- **VirtualBox** – used to create and run the virtual machines
- **Kali Linux** – used as the scanning and traffic-generation system
- **Windows 11 VM** – used as the target endpoint
- **Nmap** – used to generate reconnaissance and service detection traffic
- **Wireshark** – used to capture and inspect packets on the internal lab interface

---

## Lab Setup

The lab was built using two virtual machines connected to the same internal VirtualBox network.

### Systems

- **Kali Linux**
  - role: attacker / scanner / packet capture system
  - internal IP: `192.168.100.10`

- **Windows 11 VM**
  - role: target endpoint
  - internal IP: `192.168.100.20`

### Network Configuration

Both VMs were connected using:

- **Adapter 1** = Internal Network (`labnet`)
- **Adapter 2** = NAT

The internal network was used for direct communication between the two VMs, while NAT was kept for internet access when needed.

---

## Environment Preparation

### Kali Internal Interface Configuration

A static IP address was assigned to Kali’s internal interface:

```bash
sudo ip addr add 192.168.100.10/24 dev eth0
sudo ip link set eth0 up
```

### Windows Internal Interface Configuration

A static IP address was assigned to the internal Ethernet adapter in Windows:

- IP address: `192.168.100.20`
- Subnet mask: `255.255.255.0`

### Windows ICMP Rule

To allow ping responses from the Windows endpoint, the following firewall rule was added:

```powershell
netsh advfirewall firewall add rule name="Allow ICMPv4 Echo" protocol=icmpv4:8,any dir=in action=allow
```

---

## Connectivity Validation

After assigning the IP addresses, connectivity between the two systems was verified.

### Kali to Windows

```bash
ping 192.168.100.20
```

### Windows to Kali

```powershell
ping 192.168.100.10
```

Successful replies from both systems confirmed that the internal lab network was working correctly.

---

## Traffic Generation and Analysis

### 1. Basic Nmap Scan

The first Nmap scan was run from Kali against the Windows endpoint:

```bash
nmap 192.168.100.20
```

This initial scan reported that the host appeared down. This commonly happens when host discovery responses are limited or blocked.

### 2. Nmap Scan with Host Discovery Disabled

A second scan was run using `-Pn`:

```bash
nmap -Pn 192.168.100.20
```

This told Nmap to treat the target as up even if standard host discovery did not succeed.

### 3. Service Detection Scan

A deeper scan was then run with service detection enabled:

```bash
nmap -Pn -sV 192.168.100.20
```

The result showed:

- the host was reachable
- most scanned ports were filtered
- the Windows endpoint exposed very limited network surface
- firewall-based filtering was likely present on the target

This was a useful finding because it demonstrated that the host could be reached, but most common ports were not openly responding.

---

## Wireshark Packet Capture

Wireshark was opened on Kali and configured to capture traffic on:

- **eth0** → internal lab interface (`192.168.100.10`)

While Wireshark was capturing, traffic was generated again using:

```bash
ping 192.168.100.20
nmap -Pn 192.168.100.20
```

The packet capture showed:

- ARP activity between the two systems
- ICMP traffic during connectivity testing
- repeated TCP SYN packets from Kali to the Windows endpoint during scanning

This provided packet-level evidence of reconnaissance behavior and showed how Nmap scanning appears in Wireshark.

---

## Key Findings

From the packet capture and scan output, I observed the following:

- The Windows endpoint was reachable on the internal network.
- ICMP traffic confirmed successful connectivity between both VMs.
- Nmap host discovery alone was not sufficient because the target did not respond in the expected way.
- Using `-Pn` allowed scanning to continue without depending on host discovery.
- The Windows host appeared to have most scanned ports filtered, which suggests firewall filtering or limited exposed services.
- Wireshark clearly showed TCP SYN packets from Kali to the target, which is consistent with port scanning behavior.
- Packet details in Wireshark made it possible to inspect source IP, destination IP, ports, protocol layers, and raw bytes.

---

## Screenshots Included

This repository includes screenshots of the main steps and results:

- `kali-windows-ping.png`
- `windows-kali-ping.png`
- `nmap-kali.png`
- `nmap -Pn -sV.png`
- `wireshark-capture-started.png`
- `wireshark-packet-capture.png`
- `packet-details.png`

---

## Project Structure

```text
ids-packet-analysis-lab/
├── README.md
├── project_notes.md
├── kali-windows-ping.png
├── windows-kali-ping.png
├── nmap-kali.png
├── nmap -Pn -sV.png
├── wireshark-capture-started.png
├── wireshark-packet-capture.png
└── packet-details.png
```

---

## What I Learned

This project taught me several useful lessons.

First, I learned how to build a small isolated network lab in VirtualBox and manually configure host communication when automatic addressing was not available.

Second, I learned how Nmap reconnaissance behaves in practice. A target may still be alive even if a default scan says the host is down. Using the correct scan options is important when host discovery is limited.

Third, I learned how Wireshark can be used to validate what a scanning tool is doing. Instead of relying only on Nmap output, I was able to see the actual ARP, ICMP, and TCP SYN packets on the wire.

Most importantly, this project helped me connect network scanning, packet capture, and defender visibility in one workflow.

---

## Why This Project Matters

This project is useful because it reflects real-world blue team and SOC investigation skills, including:

- network troubleshooting
- reconnaissance detection
- packet analysis
- scan validation
- endpoint communication analysis
- understanding how packet-level evidence supports investigation

This makes the project relevant for roles such as:

- SOC Analyst
- Cybersecurity Analyst
- Network Security Analyst
- Blue Team Analyst
- Security Monitoring Analyst

---

## Future Improvements

This lab can be improved further by:

- adding Suricata or Snort for IDS alerting
- capturing and analyzing more advanced scan types
- testing SQL injection or HTTP-based attack traffic in a safe lab
- tuning detection rules based on observed packet patterns
- correlating packet captures with IDS alerts
- mapping observed activity to MITRE ATT&CK tactics and techniques

---

## Conclusion

This project gave me practical experience in building a small network analysis lab, generating realistic reconnaissance traffic, and studying the results through packet capture.

By using Kali, Windows, Nmap, and Wireshark together, I was able to observe how attacker scanning activity appears on the network and how packet analysis can be used to validate and explain suspicious traffic in a controlled environment.
