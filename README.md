# Azure Automated Threat Intelligence & Incident Response Pipeline 
For this project, I architected and built a comprehensive, end-to-end automated threat intelligence and incident response pipeline entirely within the Azure cloud environment. I deployed an exposed RDP virtual machine to act as a sensor to attract and monitor live brute-force attacks. To proactively identify malicious actors, I configured an Ubuntu server running MISP to pull and aggregate live Cyber Threat Intelligence (CTI) feeds, utilizing Python scripts hosted within an Azure Function App to ingest and synchronize those threat indicators directly into my Sentinel Threat Intelligence.

I engineered custom Kusto Query Language (KQL) detection rules within Microsoft Sentinel to analyze infrastructure telemetry and pinpoint failed login attempts against the RDP VM. These rules were configured with entity mapping to automatically extract and classify the attacker's IP addresses, generating high-fidelity security incidents and alerts.

Finally, I developed a automated response workflow using Microsoft Sentinel Automation Rules and Playbooks, which leverage the Logic Apps engine. These playbooks trigger instantly on incident creation, executing a series of steps to automatically add the confirmed attacker IPs to a dedicated Azure Firewall IP Group, thereby neutralizing the threat at the perimeter without manual intervention.


<br>

<p align="center">
  <img width="950"  alt="Gemini_Generated_Image_r5ilhir5ilhir5il" src="https://github.com/user-attachments/assets/25554505-5853-49c4-8485-0411f22cfa8e" />
</p>


<br>

# Key Features & Capabilities
* Telemetry & Attack Surface Simulation: Configured an exposed RDP virtual machine environment in Azure to monitor and capture live brute-force attacks from malicious actors.
* Threat Intelligence Sourcing: Configured an Ubuntu server running MISP to pull and aggregate live Cyber Threat Intelligence (CTI) feeds.

* Automated Ingestion Pipeline: Developed custom Python scripts hosted within an Azure Function App to seamlessly ingest, process, and synchronize those active threat indicators (IPs) into the security ecosystem.


* Detection Engineering: Engineered custom KQL detection rules targeting failed login attempts to generate automated security incidents and alerts from infrastructure telemetry, utilizing entity mapping to classify attacker IP addresses.

* Incident Response Orchestration: Architected an automated mitigation workflow leveraging Microsoft Sentinel and Defender XDR to instantly respond to security incidents.

* Automated Perimeter Defense: Developed orchestration workflows using Microsoft Sentinel Playbooks, Automation Rules, and Azure Logic Apps to dynamically add malicious attacker IPs to Azure Firewall blocklists.

<br>


# Tech Stack
* Cloud Platform: Microsoft Azure

* SIEM & XDR: Microsoft Sentinel, Microsoft Defender XDR

* Threat Intelligence: MISP (Malware Information Sharing Platform)

* Automation & Orchestration: Microsoft Sentinel Playbooks, Automation Rules, Azure Logic Apps

* Development & Scripting: Python, Azure Functions, Kusto Query Language (KQL)

* Networking & Security: Azure Firewall, IP Groups

