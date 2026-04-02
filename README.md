# 🔐 Zero-Day Attack Simulation & Detection Lab

## 📌 Project Overview

This project demonstrates a simulated zero-day attack in a controlled virtual environment.

The goal was to:

* Simulate real-world attack techniques
* Gain unauthorized access
* Analyze vulnerabilities
* Detect and prevent attacks

---

## 🧪 Lab Setup

* **Attacker Machine:** Kali Linux
* **Target Machine:** Ubuntu
* **Environment:** VirtualBox (NAT Network)

---

## ⚔️ Attack Methodology

### 1. Reconnaissance

* Network scanning using:

```bash
arp-scan --localnet
```

### 2. Target Identification

```bash
nmap -O <target-ip>
```

### 3. Brute Force Attack

```bash
hydra -L usernames.txt -P passwords.txt ssh://<target-ip>
```

### 4. Gaining Access

```bash
ssh username@<target-ip>
```

### 5. Privilege Escalation

```bash
sudo su
```

### 6. Backdoor Creation

* SSH key injection for persistent access

---

## 🔍 Detection Techniques

* Log analysis:

```bash
cat /var/log/auth.log | grep "Failed password"
```

* Identified:

  * Failed login attempts
  * Unauthorized remote access

---

## 🚨 Vulnerabilities Found

* Weak passwords
* No brute-force protection
* Excessive sudo privileges
* No monitoring system
* Backdoor persistence via SSH keys

---

## 🛡️ Prevention Strategies

* Use Fail2Ban (block brute-force)
* Enable MFA
* Strong password policies
* Restrict SSH access
* Monitor logs continuously
* Remove unauthorized SSH keys

---

## 🚀 Skills Demonstrated

* Penetration Testing
* Network Scanning
* Brute Force Attacks
* Privilege Escalation
* Log Analysis


---

## ⚠️ Disclaimer

This project is created for educational purposes only. All testing was done in a controlled lab environment.

---

