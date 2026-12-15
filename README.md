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
**Target IP Address:** 1`92.168.91.129`

**Command:**

`ip addr`

<img width="490" height="242" alt="1meta-ip" src="https://github.com/user-attachments/assets/558e9077-ffa0-47fc-81fd-adbaa635970e" />

## 5. Host Discovery Scan

**Command:**

`nmap -sn 192.168.91.129`

**Purpose:** To check whether the target host is active.

<img width="432" height="153" alt="2 nmap-sn" src="https://github.com/user-attachments/assets/382bb1da-4c6b-4840-a8e6-6d30ca04e022" />

<img width="418" height="91" alt="3 host-discovery" src="https://github.com/user-attachments/assets/21a28384-5209-4df8-95c8-3fbd2f666a05" />

## 6. Port Scanning

**Command:**

`nmap -p- 192.168.72.130`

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

<img width="815" height="308" alt="4 port san ip target" src="https://github.com/user-attachments/assets/1849515b-de1a-45c3-9150-3fc120c6fd6b" />

<img width="304" height="62" alt="5 sn port scan" src="https://github.com/user-attachments/assets/9eed48a6-3a7b-4b64-821d-1d9d2ee3f3ca" />

## 7. Service and Version Detection

**Command:**

`nmap -sV 192.168.91.129`

**Purpose:** To identify running services and their versions.

| Option | Meaning |
|---|---|
| -sV | Service and version detection |

<img width="845" height="356" alt="6 sV scan " src="https://github.com/user-attachments/assets/0aa30e99-958e-4aee-a021-430a5c569f76" />

<img width="470" height="78" alt="7 sn service scan " src="https://github.com/user-attachments/assets/b26a0689-214d-4a63-987d-73f28011097c" />

## 8. Operating System Detection

**Command:**

`nmap -O 192.168.91.129`

**Purpose:** To estimate the target operating system

<img width="848" height="338" alt="8 O scan" src="https://github.com/user-attachments/assets/e60ab1f7-22f9-4c5c-8f77-e855c5207706" />

<img width="461" height="74" alt="9 sn os " src="https://github.com/user-attachments/assets/102cc2b7-ab93-4dd8-af72-7a85a4708f5f" />

## 9. Vulnerability Scanning Using NSE

**Command:**

`nmap --script vuln 192.168.91.129`

**Purpose:** To check for potential security vulnerabilities.

<img width="848" height="358" alt="10 vn 1" src="https://github.com/user-attachments/assets/a1787094-992b-42ae-aa5a-886fbc88f9bc" />

<img width="851" height="375" alt="11 vn2" src="https://github.com/user-attachments/assets/f8f9c548-812b-4665-add7-4bcb0ed7c913" />

<img width="854" height="371" alt="12 vn 3" src="https://github.com/user-attachments/assets/3de42dce-5de5-4f5b-9362-2c1d38200bd0" />

<img width="841" height="362" alt="13vn4" src="https://github.com/user-attachments/assets/a80e6494-fec1-4b63-b0cb-36b6a1bbfaeb" />

<img width="839" height="371" alt="14 vn5" src="https://github.com/user-attachments/assets/bc571e90-a2e5-4e41-acf9-e3bda773ae3a" />

<img width="841" height="370" alt="15 vn6" src="https://github.com/user-attachments/assets/738ba617-87a4-473d-8238-703d1751fc8e" />

<img width="847" height="143" alt="16 vn7" src="https://github.com/user-attachments/assets/3f0f9a03-a6a1-4a84-bfc8-34dbd71baf42" />

<img width="587" height="67" alt="17 vn8" src="https://github.com/user-attachments/assets/2304a78f-66ce-4c7f-a27e-349547600fd2" />

## 10. Aggressive Scanning

**Command:**

`nmap -A 192.168.91.129`

**Purpose:** To collect detailed information about ports, services, versions, and the operating system.

<img width="839" height="338" alt="18 agrice scan1" src="https://github.com/user-attachments/assets/3e312681-1d9b-4ed9-8394-252735518eef" />

<img width="806" height="57" alt="19 agrice scan 2" src="https://github.com/user-attachments/assets/05c08b52-bf64-4703-8e24-4b91b6f6cc53" />

## 11. Scan Summary and Analysis

| Scan Type | Command | Purpose |
|---|---|---|
| Host Discovery | `nmap -sn 192.168.91.129` | Check host availability |
| Port Scanning | `nmap -p- 192.168.91.129` | Find open TCP ports |
| Service Detection | `nmap -sV 192.168.91.129` | Detect services and versions |
| OS Detection | `nmap -O 192.168.91.129` | Estimate operating system |
| Vulnerability Scan | `nmap --script vuln 192.168.91.129` | Check potential vulnerabilities |
| Aggressive Scan | `nmap -A 192.168.91.129` | Gather detailed information |

## 12. Results and Findings

- Host discovery checks whether the target is reachable.
- Port scanning identifies accessible ports.
- Service detection attempts to identify running software.
- OS detection estimates the target operating system.
- NSE scripts check for potential vulnerabilities.
- Aggressive scanning gathers additional target information.
Actual findings should be based on the terminal outputs.

## 13. Conclusion

This project provided practical experience with Nmap network scanning and enumeration using Kali Linux and Metasploitable 2 in an authorized lab environment.

## 14. Disclaimer

This project is for educational purposes only. Scanning should be performed only on systems owned by the user or with explicit authorization.# Nmap Network Scanning and Enumeration Lab
