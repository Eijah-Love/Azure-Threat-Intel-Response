# Automated IP Blocking & Firewall Integration
<br>

## Architecture & Overview
* Established an automated response pipeline within the resource group to ingest malicious indicators of compromise (IoCs) and enforce real-time mitigation actions at the network edge.
* Integrated Microsoft Sentinel automated playbooks with Azure Firewall and IP Groups to dynamically block attacker IP addresses identified during threat detection.
<br>

## 1. Sentinel Automation Rule & Playbook Integration
* Created automated workflows within Microsoft Sentinel triggered by high-severity security incidents, such as failed local sign-ins or brute-force attempts.
* Linked Logic App playbooks designed to parse compromised IP addresses from incident entities and automatically update the IP group collection.

<p align="center">
  <img width="850" alt="Screenshot 2026-07-28 200215" src="https://github.com/user-attachments/assets/cabad07e-35f7-46bc-ae84-43afcc67b19e" />
</p>

---

<br>

## 2. Logic App Workflow & Designer Configuration
* Configured the workflow to ingest Microsoft Sentinel incident data, extract malicious IP entities, read resource attributes, and initialize update loops.
* Utilized variable arrays to parse and bundle the identified threat actors before executing updates against the IP group.

<p align="center">
  <img width="850" alt="Screenshot 2026-07-28 200829" src="https://github.com/user-attachments/assets/62f1ecd2-ee2b-436e-b7d7-6cd33b7c5ace" />
</p>

---
<br>

## 3. Execution Monitoring & Run History
* Inspected the Logic App overview and run history within the resource group to monitor successful trigger rates, execution durations, and historical workflow runs.

<p align="center">
  <img width="850" alt="Screenshot 2026-07-28 200440" src="https://github.com/user-attachments/assets/50891b5a-3fdb-4014-b893-d3313e48114a" />
</p>


<p align="center">
  <img width="850" alt="Screenshot 2026-07-28 200940" src="https://github.com/user-attachments/assets/2062a65e-9ad0-4eec-800b-b0447ad7ef72" />
</p>

---
<br>

## 4. Verification
* Confirmed successful drop telemetry and verified updated block lists within the monitoring logs.

<p align="center">
  <img width="850" alt="image" src="https://github.com/user-attachments/assets/c9569b40-c714-45bd-9549-352ad68f58df" />
</p>
