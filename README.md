# Nmap-Network-Scanning-and-Enumeration-Lab

## 1. introduction
Nmap (Network Mapper) is an open-source tool used for network discovery and security auditing. It helps identify active hosts, open ports, running services, service versions, and operating systems.

This project demonstrates different Nmap scanning techniques using Kali Linux and Metasploitable 2 in a virtual lab environment. It includes Host Discovery, Port Scanning, Service and Version Detection, OS Detection, Vulnerability Scanning, and Aggressive Scanning.

The main purpose of this project is to gain practical knowledge of network scanning, understand exposed services, and learn basic security assessment techniques in an authorized environment.

## 2. objective
- To understand Nmap scanning techniques.
- To discover active hosts.
- To identify open ports.
- To detect the operating system.
- To perform vulnerability scanning.
- To analyze scan results.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Scanning machine |
| Nmap | Network scanning |
| Metasploitable 2 | Lab target |
| VMware | Virtual machine environment |
| Terminal | Execute commands |

## 4. Lab Setup and Target Identification
Target IP Address: 192.168.91.129

Command:

ip addr

<img width="490" height="242" alt="1meta-ip" src="https://github.com/user-attachments/assets/558e9077-ffa0-47fc-81fd-adbaa635970e" />

## 5. Host Discovery Scan

Command:

nmap -sn 192.168.72.130

Purpose: To check whether the target host is active.

<img width="432" height="153" alt="2 nmap-sn" src="https://github.com/user-attachments/assets/2b11f537-d3d8-407a-951d-54e38f0532ce" />

<img width="418" height="91" alt="3 host-discovery" src="https://github.com/user-attachments/assets/39620310-ded4-4ffe-bb4e-811190d2e2da" />






