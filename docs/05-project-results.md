# Project Results & Threat Analytics
<br>

## Architecture & Overview
* Evaluated aggregated threat intelligence telemetry and automated incident response results collected within Microsoft Sentinel and Azure Firewall.
* Analyzed global attack distributions, active block lists, and high-severity security incidents generated over the monitoring period.


<br>

## 1. Global Attack Distribution & Telemetry Analysis
* Queried Microsoft Sentinel log analytics to aggregate attack volume and unique attacking IP counts categorized by source country, recording over 420,000 total attacks across 155 unique IPs.
* Identified top geographic sources of malicious traffic (such as Germany, Spain, and Monaco) driving high-frequency authentication attempts.
<br>
<p align="center">
  <img width="737" height="411" alt="Screenshot 2026-07-29 090820" src="https://github.com/user-attachments/assets/9e2242fc-6956-480b-89a9-651deecb1af3" />
</p>
<br>
<p align="center">
  <img width="550" alt="Screenshot 2026-07-29 085330" src="https://github.com/user-attachments/assets/d55efd9d-e3b4-4f26-a3a0-3102e5c62d5b" />
</p>
<br>
<p align="center">
  <img width="1000" alt="Screenshot 2026-07-29 085211" src="https://github.com/user-attachments/assets/38f39636-25dd-4553-b148-3381c43b54d8" />
</p>

<p align="center">
  <img width="1000" alt="Screenshot 2026-07-29 085246" src="https://github.com/user-attachments/assets/d623b4cb-9aaf-4803-a650-886b1dca046e" />
</p>
<br>

---
<br>

## 2. Security Incident Generation
* Monitored active Microsoft Sentinel security incidents resulting from automated detection rules tracking failed local sign-ins and brute-force activity, recording over 40,000 incidents of brute force attempts.
* Validated high-severity alert generation mapping directly to incoming threat telemetry.

<p align="center">
  <img width="1539" height="959" alt="image" src="https://github.com/user-attachments/assets/10d40c9e-344d-4937-940b-7cd5e53ebd53" />
</p>

---
<br>

## 3. Automated IP Mitigation & Active Block Lists
* Verified active threat mitigation enforcement through populated IP address groups containing dynamically added malicious indicators.
* Confirmed successful ingestion of blocked threat actors, actively mitigating over 100 unique IP addresses to safeguard network resources.

<p align="center">
  <img width="1202" height="568" alt="Screenshot 2026-07-30 101255" src="https://github.com/user-attachments/assets/1410ad86-619e-4e67-99ee-7b2ef267c035" />
</p>
