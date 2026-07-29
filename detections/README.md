# Detections Overview

This folder contains custom detection rules and queries used within Microsoft Sentinel to identify security threats, track malicious activity, and generate high-fidelity incidents.

<br>

## Included Detection Rules

### RDP Brute-Force Detection (`rdp_brute_force_kql.kql`)
* **Purpose:** Analyzes infrastructure telemetry to pinpoint failed login attempts and unauthorized access indicators targeting exposed virtual machines.
* **Engine:** Written in Kusto Query Language (KQL) for Microsoft Sentinel.
* **Key Features:** Configured with entity mapping to automatically extract and classify attacker IP addresses, enabling seamless integration with automated incident response playbooks.
<br>

### Successful Sign-In Detection (`successful_sign_in_kql.kql`)
* **Purpose:** Monitors authentication telemetry to track successful user logons and flag potential unauthorized access or compromised credentials.
* **Engine:** Written in Kusto Query Language (KQL) for Microsoft Sentinel.
* **Key Features:** Correlates authentication success events with geographical and IP entity mapping to detect anomalous session access.
<br>

### Threat Intelligence Mapping Rules (`ti_mapping_rules/`)
* **Purpose:** Integrates custom and automated Threat Intelligence (TI) indicators (such as file hashes, IP addresses, domains, and URLs) directly with live workspace telemetry.
* **Engine:** Scheduled analytics rules mapped to common security event logs, VM connections, and DNS events.
* **Key Features:** Dynamically flags high-severity matches against known malicious indicators to accelerate threat hunting and automated containment. Contains specific sub-rules organized within the folder.
