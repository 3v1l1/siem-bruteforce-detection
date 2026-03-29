## SIEM Brute Force Attack Detection using Splunk

## Objective
This project simulates a real-world SOC detection scenario using Splunk SIEM.

## Tools Used
- Splunk Cloud (SIEM platform)
- Linux (Zorin OS) – log generation
- SSH – simulation of failed login attempts
- SPL (Search Processing Language)

## Attack Scenario

An attacker attempts to gain unauthorized access by repeatedly trying incorrect passwords via SSH login.

These repeated failures are logged in the system and analyzed in Splunk to detect brute-force behavior.

## Project Steps
1. Generated failed login attempts using SSH
2. Collected logs from /var/log/auth.log
3. Uploaded logs into Splunk
4. Queried logs to detect failed login activity
5. Extracted IP addresses of attackers
6. Identified brute-force attempts using thresholds
7. Visualized attack timeline

## Key Queries

### Failed Login Detection

index=main "Failed password"


### IP Analysis

index=main "Failed password"
| rex "from (?<src_ip>\d+.\d+.\d+.\d+)"
| stats count by src_ip
| sort -count


### Brute Force Detection

index=main "Failed password"
| rex "from (?<src_ip>\d+.\d+.\d+.\d+)"
| stats count by src_ip
| where count > 5


### Timeline Analysis

index=main "Failed password"
| timechart count

## Findings

- Detected multiple failed login attempts from the same IP address
- Identified repeated authentication failures indicating brute-force activity
- Observed attack patterns over time using time-based analysis
- Successfully simulated and detected suspicious login behavior using SIEM queries
- Example: IP 127.0.0.1 generated multiple failed login attempts indicating brute-force behavior.

## Screenshots

### Data Uploaded
![Data](Screenshots/data_uploaded.png)

### Failed Logins
![Failed](Screenshots/failed_logins.png)

### IP Analysis
![IP](Screenshots/ip_analysis.png)

### Brute Force Detection
![Brute](Screenshots/bruteforce_detected.png)

### Attack Timeline
![Brute](Screenshots/attack_timeline.png)

## Key Takeaway

This project demonstrates the ability to detect, analyze, and investigate brute-force attacks using SIEM tools, reflecting real SOC analyst responsibilities.
