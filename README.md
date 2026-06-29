# linux-firewall-log-analysis
A Linux iptables firewall rule-base optimization project resolving shadow rules, improving performance with stateful inspection, and implementing traffic logging.
# Firewall Rule-Base Optimization & Log Analysis

## Overview
Analyzed and optimized a misconfigured firewall rule set using 
Linux iptables, resolving rule shadowing conflicts and implementing 
logging mechanisms to monitor denied traffic.

## Tools Used
- Linux (Kali Linux)
- iptables
- Wireshark
- journalctl

## Problem Identified
The initial configuration contained a shadow rule — an overly 
permissive rule placed at the top that allowed all traffic, 
causing all subsequent rules to be ignored.

## Solution Applied
Rules were restructured following the "most specific to most 
general" principle:

1. Allow established/related connections (stateful inspection)
2. Deny Guest Network (192.168.10.0/24)
3. Allow CEO Laptop (10.0.0.5)
4. Allow Web Server traffic on port 80 (10.0.0.100)
5. Log all denied traffic with prefix "DROP:"
6. Deny all remaining traffic

## Key Implementations
- Resolved rule shadowing conflict
- Introduced stateful inspection to reduce CPU overhead
- Configured traffic logging via journalctl
- Verified blocked traffic using Wireshark packet capture

## Outcome
Unauthorized traffic was successfully blocked and logged while 
necessary traffic was permitted, resulting in a secure and 
efficient firewall configuration.
