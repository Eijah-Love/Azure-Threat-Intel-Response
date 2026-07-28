# Detections Overview

This folder contains custom detection rules and queries used within Microsoft Sentinel to identify security threats, track malicious activity, and generate high-fidelity incidents.

## Included Detection Rules

### RDP Brute-Force Detection (`rdp_brute_force_kql.kql`)
* **Purpose:** Analyzes infrastructure telemetry to pinpoint failed login attempts and unauthorized access indicators targeting exposed virtual machines.
* **Engine:** Written in Kusto Query Language (KQL) for Microsoft Sentinel.
* **Key Features:** Configured with entity mapping to automatically extract and classify attacker IP addresses, enabling seamless integration with automated incident response playbooks.
