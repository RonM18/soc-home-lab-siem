# soc-home-lab-siem
# SOC Analyst Home Lab: SIEM & Threat Detection

## Objective
Build a virtualized Security Operations Center (SOC) home lab to practice log ingestion, alert creation, network traffic analysis, and incident investigation using Splunk and Linux.

## Host & Virtual Architecture
* **Host Machine:** Apple Mac Mini (M2 Max, 16GB RAM, 1TB SSD)
* **Hypervisor:** VMware Fusion Pro (Personal Use)
* **Network Design:** Isolated Host-Only / Private virtual network

### Virtual Machines

| VM Name | OS & Architecture | Specs | Role |
| :--- | :--- | :--- | :--- |
| `Ubuntu-SIEM-Server` | Ubuntu Server 24.04 LTS (ARM64) | 2 vCPU, 6GB RAM, 60GB NVMe | Monitored Linux endpoint & Splunk SIEM server |
| `Kali-Attacker` | Kali Linux (ARM64) | 2 vCPU, 4GB RAM, 40GB NVMe | Attack simulation & traffic generation (Nmap, Hydra) |

## Build Log & Troubleshooting

### Phase 1: Hypervisor & Base VM Setup
* Installed VMware Fusion on macOS.
* Created a custom ARM64 Linux virtual machine (`Ubuntu-SIEM-Server`) configured with 6GB RAM and a 60GB virtual disk.

#### Troubleshooting Note: VMware UEFI Boot Manager Loop
* **Issue:** When starting the newly created virtual machine for the first time, it booted into the UEFI Boot Manager screen (`Boot normally` failed) instead of launching an operating system installer.
* **Root Cause:** VMware Fusion creates an empty virtual hardware shell without a pre-installed OS, and no installation `.iso` image had been downloaded or attached to the virtual CD/DVD drive yet.
* **Resolution:** Downloaded the official **Ubuntu Server ARM64** `.iso` image, attached it via **Virtual Machine > CD/DVD (SATA) > Choose a disc or disc image**, and selected `EFI VMware Virtual SATA CDROM Drive` from the Boot Manager menu.
### Phase 2: Splunk SIEM & Universal Forwarder Deployment
* **Architecture Adjustment:** Because Splunk Enterprise provides native ARM64 support for macOS while the standard Linux `.deb` package targets `x86_64`, I deployed **Splunk Enterprise** natively on the macOS host (`port 8000` web UI, `port 9997` receiver) and installed the **Splunk Universal Forwarder (ARM64)** on `Ubuntu-SIEM-Server`.
* **Log Ingestion Configured:** Added `/var/log/auth.log` as a monitored data input on the Ubuntu forwarder and enabled `boot-start` persistence.
* **Verification:** Confirmed real-time ingestion of Linux `sudo` and authentication events inside Splunk (`index=main host=soc-siem-home-lab`).
<img width="1297" height="846" alt="Screenshot 2026-11-17 at 11 02 51 PM" src="https://github.com/user-attachments/assets/d9c01573-4820-4350-8c20-6c2999b14047" />
<img width="1911" height="1077" alt="Screenshot 2026-11-17 at 10 46 13 PM" src="https://github.com/user-attachments/assets/bb8b40ea-122a-4040-ae4a-d248616363a4" />
Here is an example of my first successful logging of my ubuntu VM.

#### Phase 1: Red Team Attacker Setup (Kali Linux ARM64)

#### Objective

Deploy an isolated **Kali Linux (ARM64)** virtual machine in VMware Fusion on Apple Silicon to act as the external Red Team attacker node. Separating the attacker and target across distinct VMs generates realistic network telemetry (src_ip -> dest_ip) for SIEM ingestion and detection engineering in Splunk. 

#### Lab Architecture

* **Host Machine:** macOS (Apple Silicon M2 Max, 16GB RAM) running **Splunk Enterprise** (SIEM Receiver)
* **Blue Team Target (VM 1):** Ubuntu Server ARM64 running **Splunk Universal Forwarder** (monitoring /var/log/auth.log)
* **Red Team Attacker (VM 2):** Kali Linux ARM64 (kali-linux-2026.3-installer-arm64.iso)
* **Virtual Network:** VMware Fusion NAT / Host-Only subnet enabling isolated VM-to-VM traffic

#### Deployment & Troubleshooting Log

##### 1. Virtual Machine Provisioning

* Downloaded the official kali-linux-2026.3-installer-arm64.iso image from Kali.org.
* **Roadblock & Resolution:** VMware Fusion's standard "Install from disc or image" wizard hung while auto-detecting the ARM64 ISO metadata (leaving the *Continue* button disabled). Bypassed the auto-detect hang by creating a **Custom Virtual Machine** configured for **Debian 12.x 64-bit Arm**, allocating a 20GB virtual NVMe disk (/dev/nvme0n1), and manually mounting the Kali ISO via the virtual **CD/DVD (SATA)** drive settings.
* <img width="1426" height="933" alt="Screenshot 2026-12-01 at 10 59 59 PM" src="https://github.com/user-attachments/assets/28392529-2ca9-4c0d-9710-a53ff15d668f" />
<img width="1024" height="669" alt="image (1)" src="https://github.com/user-attachments/assets/225c68ab-5084-4707-b48d-88f9f1ca042f" />


##### 2. OS Installation & Partitioning

* Booted into the Kali installer, configured a non-root operator account, and partitioned /dev/nvme0n1 using guided single-partition ext4 + swap layout.
* Installed the default Xfce desktop environment and core Kali toolset (nmap, hydra, etc.).

##### 3. Post-Install Hygiene & Next Steps

* [ ] Disconnect the virtual CD/DVD ISO image in VMware settings and take a clean baseline VMware snapshot (Kali-Clean-Base).
* [ ] Verify virtual network subnet alignment (ip a) and ICMP reachability (ping) between Kali (VM 2) and Ubuntu Server (VM 1).
* [ ] Execute controlled reconnaissance (nmap) and SSH authentication tests (hydra) from Kali to validate real-time alert ingestion in Splunk.
* [ ] <img width="1283" height="826" alt="Screenshot 2026-12-01 at 11 23 16 PM" src="https://github.com/user-attachments/assets/9d4c6e7e-b809-41f5-af59-a8055d8a7b62" />
## Detection Lab 1: SSH Failed Login Simulation & Detection

### Objective
Verify end-to-end log ingestion from the monitored Ubuntu Server endpoint into Splunk Enterprise by simulating unauthorized SSH authentication attempts from a Kali Linux attacker VM.

### Lab Architecture Flow
`Kali Linux (Attacker VM)` ➔ **SSH Brute-Force Attempt (Port 22)** ➔ `Ubuntu Server (Target Endpoint)` ➔ **Splunk Universal Forwarder (`/var/log/auth.log`)** ➔ `Splunk Enterprise SIEM (macOS Host)`

---

### 1. Attack Simulation (Red Team)
From the Kali Linux VM, I verified network reachability and initiated failed SSH login attempts against a non-existent user (`fakeuser`) on the Ubuntu target:

```bash
# Verify connectivity to target endpoint
ping -c 3 <UBUNTU_TARGET_IP>

# Simulate unauthorized SSH authentication attempts
ssh fakeuser@<UBUNTU_TARGET_IP>
```

---

### 2. Telemetry & Log Ingestion
* **Log Source:** `/var/log/auth.log`
* **Forwarding Mechanism:** Splunk Universal Forwarder configured as a `systemd` service forwarding to Splunk Enterprise on port `9997`.

---

### 3. SIEM Detection Query (Blue Team)
In Splunk Web (`Search & Reporting`), I ran the following SPL query to isolate failed authentication events:

```spl
index=* "Failed password"
```

#### Detection Analysis & Key Findings
* **Event Trigger:** `sshd` logged `Failed password for invalid user fakeuser` inside `/var/log/auth.log`.
* <img width="1913" height="1027" alt="Screenshot 2026-12-01 at 11 45 45 PM" src="https://github.com/user-attachments/assets/377d35d3-62dd-477b-8193-afd6103ee65f" />
* **Indicators of Compromise (IoCs):**
  * **Source IP:** Kali Linux VM IP address
  * **Target Account:** `fakeuser` (invalid user enumeration)
  * **Protocol / Port:** SSH (TCP/22)
* **MITRE ATT&CK Mapping:** `T1110` – Brute Force
* <img width="1913" height="1027" alt="PNG image" src="https://github.com/user-attachments/assets/0400d51b-5fc9-404a-a826-ccc87d4648d7" />
Here is a successful alert of the failed login from my kali machine


---

### 4. Troubleshooting Notes
* **Splunk Boot-Start:** Required stopping the `splunkd` daemon (`splunk stop`) before enabling `systemd` persistence (`splunk enable boot-start`), then restarting the service.
* **Shell Syntax (`zsh`):** Ensured angle brackets (`< >`) around placeholder IPs were omitted to prevent `zsh` redirection parse errors.

### Phase 1.2: Network Reconnaissance & Service Enumeration (Nmap)


Objective

Simulate external network reconnaissance (MITRE ATT&CK T1046: Network Service Discovery) from the Kali Linux Red Team VM against the Ubuntu Blue Team server, and verify how port scanning versus service banner grabbing appears in Splunk SIEM logs.

Attack Execution (Red Team — Kali Linux)

• Target IP: 192.168.35.129 (Ubuntu Server ARM64)
• Timestamp: 2026-12-13 21:36 – 21:37 PST

1. Baseline Port Discovery
<img width="982" height="556" alt="download" src="https://github.com/user-attachments/assets/415d8b70-426d-42da-b49e-b5cfeb79dfeb" />
bash
nmap 192.168.35.129
Use code with caution.
• Result: Scanned the top 1,000 TCP ports in 0.63s. Reported 999 closed tcp ports (reset) and 1 open port: 22/tcp (ssh).
• Telemetry Observation: A basic TCP port probe checks port state without completing an application-layer handshake, generating minimal host-level authentication logs.

2. Service & Version Enumeration

bash
nmap -sV 192.168.35.129
Use code with caution.
• Result: Completed in 0.75s and fingerprinted the exact service and OS details:
	• Port / Service: 22/tcp open ssh
	• Version: OpenSSH 10.2p1 Ubuntu 2ubuntu3.8 (Ubuntu Linux; protocol 2.0)
	• MAC Vendor: VMware (00:0C:29:3F:2C:35)

SIEM Detection & Analysis (Blue Team — Splunk Enterprise)
<img width="1758" height="909" alt="Screenshot 2026-12-13 at 9 42 50 PM" src="https://github.com/user-attachments/assets/dbf694f4-bf25-40f6-84a7-2d809b96a6e0" />

• Log Source: /var/log/auth.log (ingested via Splunk Universal Forwarder)
• Detection Query (SPL):
spl
index=main source="/var/log/auth.log" "sshd"
| table _time, host, process, _raw
Use code with caution.
• Key Findings:
	• Unlike the default nmap scan, nmap -sV established a TCP connection to port 22 to grab the SSH protocol banner and abruptly disconnected.
	• This left an observable footprint in /var/log/auth.log at 21:37 (banner exchange / incomplete identification string from the Kali source IP), proving that active service enumeration can be detected at the host level even before a login attempt occurs.

Security Takeaways & Next Steps

• Attack Surface Validation: Confirmed only SSH (22/tcp) is exposed on the Ubuntu target, establishing a clean baseline before deploying containerized services.
• Next Step: Escalate from reconnaissance to credential access (MITRE ATT&CK T1110: Brute Force) using hydra against port 22/tcp, and engineer a threshold-based Splunk alert to detect rapid authentication failures.



### Phase 1.3: SSH Brute-Force Simulation & SIEM Detection (Hydra)
Objective

Simulate an external SSH credential brute-force attack (MITRE ATT&CK T1110.001: Password Guessing) from the Kali Linux Red Team VM against the Ubuntu Blue Team server, analyze OpenSSH's built-in IPv4 rate-limiting behavior (srclimit_penalise), and engineer a threshold-based SIEM detection query in Splunk.

Attack Execution (Red Team — Kali Linux)
<img width="1000" height="666" alt="download (1)" src="https://github.com/user-attachments/assets/33dc26cb-1847-48ee-bb7c-26fb4168bc6a" />


• Target: ssh://192.168.35.129 (Port 22/tcp)
• Timestamp: 2026-12-13 21:58 PST
• Command Executed:
bash
hydra -l admin -P ~/Documents/rockyou.txt -t 4 -vV ssh://192.168.35.129
Use code with caution.
• Parameters:
	• -l admin: Targeted non-existent administrative account to generate invalid-user authentication telemetry.
	• -P ~/Documents/rockyou.txt: Custom 11-entry password dictionary.
	• -t 4: Configured 4 parallel worker tasks to simulate concurrent connection attempts.
• Outcome: Executed all 11 authentication attempts (0 valid password found), generating rapid sequential SSH connection and authentication failure events.

SIEM Detection & Analysis (Blue Team — Splunk Enterprise)
<img width="1763" height="927" alt="Screenshot 2026-12-13 at 10 04 34 PM" src="https://github.com/user-attachments/assets/2d298fdd-9e1b-44d4-8807-7881f1582764" />


• Log Source: /var/log/auth.log (via Splunk Universal Forwarder)
• Observed Telemetry:
	1. Invalid user admin & Failed password: Logged each unsuccessful credential guess alongside Kali's source IP and ephemeral port.
	2. OpenSSH Rate-Limiting (srclimit_penalise: ipv4): Because Hydra opened 4 concurrent threads rapidly, OpenSSH triggered its native per-source IPv4 connection penalty—demonstrating host-level throttling against unauthenticated connection floods.
• Detection Query (SPL):
spl
index=main source="/var/log/auth.log" ("Failed password" OR "Invalid user" OR "srclimit_penalise")
| rex field=_raw "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count as attempt_count, values(process) as processes by src_ip
| where attempt_count >= 5
Use code with caution.

Security Takeaways & Next Steps

• Defense-in-Depth Validation: Confirmed that Splunk ingests both application-level authentication failures and daemon-level rate-limiting events (srclimit_penalise) in real time.
• Phase 1 Complete: Baseline network reconnaissance (nmap) and brute-force (hydra) telemetry are now verified and documented.
• Next Milestone (Phase 2): Take a clean VMware snapshot of Ubuntu Server, install Docker Engine, and deploy a containerized Cowrie SSH/Telnet Honeypot to capture full attacker post-exploitation commands safely.
