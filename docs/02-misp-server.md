# MISP Server Setup

<br>

## Deploying the Ubuntu VM
* Creating a new Azure Virtual Machine running Ubuntu to host the containerized MISP instance.

<p align="center">
  <img width="1000" alt="Screenshot 2026-07-28 160503" src="https://github.com/user-attachments/assets/65bc18d4-f641-406a-8d85-6954f4acd470" />
</p>

---
<br>

## Installing Docker & Docker Compose
* SSHing into the VM to install Docker engine and Docker Compose to manage the containerized MISP environment.

<p align="center">
  <img width="900" alt="4" src="https://github.com/user-attachments/assets/0f82981c-20cb-45f4-8276-74916c15ce48" />
</p>

<p align="center">
  <img width="900" alt="5" src="https://github.com/user-attachments/assets/68661414-53dc-4d10-8ca7-1cbea7bf5495" />
</p>

---
<br>

## Configuring Networking
* Opening port 443 in the Azure Network Security Group (NSG) settings to allow secure web access to the MISP GUI.

<p align="center">
  <img width="400" alt="6" src="https://github.com/user-attachments/assets/2821cf25-f862-4bbd-bc4d-59dcbdd09fd8" />
</p>

<p align="center">
  <img width="750" alt="7" src="https://github.com/user-attachments/assets/411097b2-1b8c-4ab8-a3d2-05760f9c8799" />
</p>

---
<br>

## Enabling Threat Feeds
* Logging into the MISP interface to import public threat intelligence feeds via JSON.

<p align="center">
  <img width="750" alt="8" src="https://github.com/user-attachments/assets/9a477303-72cc-4d66-8779-fa194115622e" />
</p>

<br> 

<p align="center">
  <img width="1200" alt="9" src="https://github.com/user-attachments/assets/5772ce98-e218-4470-9c0c-33a2cc9d64b5" />
</p>

<br>

* Activating feeds to start populating local instance with indicators of compromise (IoCs).

<p align="center">
  <img width="1000" alt="11" src="https://github.com/user-attachments/assets/ccef7ad7-629b-4c13-b98b-21897b2fded8" />
</p>

<br>

<p align="center">
  <img width="1000" alt="10" src="https://github.com/user-attachments/assets/9e551366-621c-4e29-9058-95d1de5a9879" />
</p>
