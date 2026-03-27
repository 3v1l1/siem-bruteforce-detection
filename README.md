# SIEM Brute Force Detection using Splunk

## Objective
Detect brute-force login attempts using Splunk SIEM by analyzing Linux authentication logs.

## Tools Used
- Splunk Cloud
- Linux (auth.log)
- SPL (Search Processing Language)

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
- Multiple failed login attempts detected
- Repeated attempts from same IP indicate brute-force activity
- Attack pattern visible over time

## Screenshots

### Data Uploaded
![Data](screenshots/data_uploaded.png)

### Failed Logins
![Failed](screenshots/failed_logins.png)

### IP Analysis
![IP](screenshots/ip_analysis.png)

### Brute Force Detection
![Brute](screenshots/bruteforce_detected.png)

### Attack Timeline
