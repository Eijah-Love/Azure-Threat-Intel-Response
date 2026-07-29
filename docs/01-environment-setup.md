# Environment Setup & Infrastructure
<br>

## Resource Group Configuration
* Established the core container for all lab components within Azure.
* Organized resources to ensure proper access control and lifecycle management.

<p align="center">
  <img width="750" alt="1" src="https://github.com/user-attachments/assets/ee9ccd6e-95b5-4eae-ac47-259d9139928e" />
</p>
<br>

---

## Virtual Machine with RDP
* Deployed a Windows/Linux virtual machine configured for remote access.
* Simulated exposed assets to generate telemetry and test incoming threat traffic.

<p align="center">
  <img width="750" alt="2" src="https://github.com/user-attachments/assets/5e98c54b-dbeb-4144-9e34-eff29bcee49d" />
</p>
<br>

---

## Microsoft Sentinel & Data Collection
* **Deploying Microsoft Sentinel:** Provisioned the SIEM workspace on top of Azure Log Analytics to aggregate security telemetry.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/df8ca986-4f9a-4a62-84a3-9b0c1ef4dead" />
</p>

* **Configuring Data Collection:** Connected log sources and security events into the workspace for monitoring and analysis.

<p align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/64c21d6f-7eb1-41f3-98eb-8cc2836c2184" />
</p>

<p align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/e8093f90-29c6-418b-8a3a-e6ca4dd24a26" />
</p>

---

## Defining Detection Rules
* Implemented custom KQL detection queries (such as RDP brute-force detection & successful local sign-ins) to flag malicious behavior and raise high-fidelity incidents.

<p align="center">
  <img width="2000" alt="image" src="https://github.com/user-attachments/assets/d595678e-d1d6-43f3-bf9a-7442e6b0fdf5" />
</p>
