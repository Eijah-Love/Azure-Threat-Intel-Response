# Azure & MISP Integration  
<br>

## Installing Sentinel Connector
* Navigated to the Microsoft Sentinel Content Hub within the workspace.
* Installed the preconfigured MISP data connector for threat intelligence synchronization.

<p align="center">
  <img width="850" alt="12" src="https://github.com/user-attachments/assets/4a6b6aef-211c-4cd2-ab2b-dc148e76901a" />
</p>

---

<br>

## Assigning Roles
* Granted necessary permissions (such as the Sentinel Contributor role) to the registered application within the Log Analytics workspace.

<p align="center">
  <img width="850" alt="13" src="https://github.com/user-attachments/assets/9126a885-109d-403e-9c1d-945482185749" />
</p>

<p align="center">
  <img width="850" alt="14" src="https://github.com/user-attachments/assets/f8a1298e-db35-4a76-9bb9-13a6e697885f" />
</p>

<br>

---

## Generating MISP API Key
* Accessed the MISP web interface to generate an authentication key.
* Provided external programmatic access for synchronization scripts to pull intelligence safely.

<p align="center">
  <img width="800" alt="15" src="https://github.com/user-attachments/assets/2e19d426-a3d4-4fe0-935f-bce971c4f37d" />
</p>

---

<br>

## Code Customization
* Utilized VS Code to modify the provided Python scripts.

* Updated specific configuration files (`__init__.py` and `config.py`) to align with environment-specific authentication parameters and indicator parsing thresholds.

* Deployed the finalized code directly from Visual Studio Code to the Azure Function App.

---

<br>

## Creating the Function App
* Deployed a Python-based Azure Function App to act as the automated bridge.

<p align="center">
  <img width="850" alt="16" src="https://github.com/user-attachments/assets/2e8e4cea-2b5e-4fe7-9de4-86ab5db714ce" />
</p>

<br>

* Configured the function to pull threat intelligence data from MISP and push indicators directly to Microsoft Sentinel.

<br>

<p align="center">
  <img width="800" alt="17" src="https://github.com/user-attachments/assets/ce237dbd-5b0d-48f8-a6f2-eb1ee01c9425" />
</p>

<p align="center">
  <img width="800" alt="Screenshot 2026-07-28 192940" src="https://github.com/user-attachments/assets/4c96f184-4ad1-400b-add0-7b0b5bc15f9f" />
</p>
