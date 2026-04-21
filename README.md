# Linux SIEM Log Monitoring & Threat Detection Lab

## Overview
Built a Splunk-based SOC lab using Ubuntu Server VM and Kali Linux to monitor Linux authentication logs, investigate suspicious activity, and create custom detection rules.

## Tools Used
- Splunk Enterprise
- Ubuntu Server VM
- Kali Linux
- Linux auth.log / syslog

## Dashboard Features
- Failed SSH Logins Over Time
- Successful SSH Logins
- Top Source IPs
- sudo Usage Activity
- Total Authentication Events

## Custom Detection Rules

### 1. Brute Force Followed by Successful Login
Detected repeated failed SSH attempts followed by successful authentication from the same source IP.

### 2. Successful Login Followed by sudo Activity
Detected successful logins followed by privileged command activity within a short time window.

## Skills Demonstrated
- SIEM Monitoring
- SPL Querying
- Log Analysis
- Detection Engineering
- Threat Hunting
- Dashboard Creation
- Incident Investigation

## Screenshots
See /screenshots folder.

## Outcome
Created a practical beginner SOC analyst project simulating real log monitoring and threat detection workflows.
