# SSH-Brute-force-detection-and-response-using-splunk-
Simulation of detection and response of SSH brute force

# Kali-as-Attacker / Ubuntu-as-Victim — Splunk auth.log Analysis & Firewall Response
Lab purpose: Educational / defensive simulation — demonstrate how an attacker-like machine (Kali) can generate authentication events on a victim (Ubuntu), ingest victim /var/log/auth.log into Splunk, identify failed login attempts, and respond by blocking malicious IPs at the firewall. Use only in a controlled lab you own.

# Summary (TL;DR)
Setup: Kali = attacker simulation, Ubuntu = victim (system logs).
Objective: Generate auth events on Ubuntu → ingest auth.log into Splunk → detect failed-password brute force pattern → automatically/manually block IP with firewall.
Focus: Monitoring, detection, response — not exploitation.

# Lab architecture & data flow

Kali (Attacker) — generates login attempts (lab-only).
Ubuntu (Victim) — /var/log/auth.log contains SSH auth events.
Splunk (SIEM) — receives Ubuntu logs (via forwarder or file upload), runs searches/detections.
Response — operator blocks identified IP on victim firewall (e.g., ufw), or triggers a scripted response.
(Include docs/architecture.png showing network: Kali ↔ Ubuntu (eth0), Ubuntu → Splunk server.)

# Safety & Ethics
Only run this lab on systems and networks you own or have explicit permission to use.
This repository is for education, detection and incident-response practice. Any misuse is your responsibility.

# What I demonstrate in this repo
How to centralize auth.log events into Splunk (high-level steps).
Splunk searches to surface failed login attempts, account bruteforce signatures and top offender IPs.
How to triage and block offending IPs at the firewall (defensive action).
Example dashboards and saved searches (recommended).

<img width="958" height="540" alt="image" src="https://github.com/user-attachments/assets/02cc7287-d29d-40ff-9f45-a05c871655a5" />


# Preparing the lab (high-level)
Create two VMs on the same isolated network: one Ubuntu (victim) and one Kali (attacker). Keep network isolated (host-only/virtual network or a lab VLAN).
Install OpenSSH on Ubuntu and ensure logs are written to /var/log/auth.log.
Configure a Splunk instance (dev license or Splunk Free) to ingest logs from Ubuntu. Use either:
Splunk Universal Forwarder on Ubuntu to send /var/log/auth.log, or
Upload the auth.log file to Splunk manually for analysis (for demo/testing).
Ensure you have console access to the Ubuntu firewall (e.g., ufw).

Note: I intentionally omit step-by-step attack commands. Focus on logging/analysis.
