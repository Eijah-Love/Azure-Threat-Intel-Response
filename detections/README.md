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

#### Included Rule Files and Descriptions:
* **`ti_map_file_hash_devicefileevents.kql`**
  * *Description:* Identifies a match in DeviceFileEvents Event data from any FileHash IOC from TI.
* **`ti_map_ip_dns_events.kql`**
  * *Description:* This rule identifies DNS requests for which response IP address is a known IoC. This analytic rule uses [ASIM](https://aka.ms/AboutASIM) and supports any built-in or custom source that supports the ASIM DNS schema.
* **`ti_map_file_hash_commonsecuritylog.kql`**
  * *Description:* Identifies a match in CommonSecurityLog Event data from any FileHash IOC from TI.
* **`ti_map_domain_dnsevents.kql`**
  * *Description:* Identifies a match in DnsEvents from any Domain IOC from TI.
* **`ti_map_ip_vmconnection.kql`**
  * *Description:* This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching for matches in VMConnection.
* **`ti_map_ip_w3ciislog.kql`**
  * *Description:* This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching for matches in W3CIISLog.
* **`ti_map_ip_network_session_events.kql`**
  * *Description:* This rule identifies a match Network Sessions for which the source or destination IP address is a known IoC. This analytic rule uses [ASIM](https://aka.ms/AboutASIM) and supports any built-in or custom source that supports the ASIM NetworkSession schema.
