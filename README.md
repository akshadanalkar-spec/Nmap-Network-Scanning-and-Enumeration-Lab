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

## 6. Port Scanning

Command:

nmap -p- 192.168.72.130

Purpose: To scan all TCP ports and identify open ports.

## 5. Port Scanning Results

**Purpose:** To scan TCP ports and identify open ports.

| Port | Common Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 80 | HTTP |
| 445 | SMB |
| 3306 | MySQL |

These are common examples; actual results may differ.

<img width="815" height="308" alt="4 port san ip target" src="https://github.com/user-attachments/assets/bbbf79ea-8cd5-4fd4-8567-2615d78983df" />

<img width="304" height="62" alt="5 sn port scan" src="https://github.com/user-attachments/assets/ca367b77-a5f5-4408-ab9c-f7afe1e8d6cb" />










