# Scripts Overview
The integration scripts inside the `MISP2Sentinel` folder interface between the MISP CTI server and Microsoft Sentinel.

<br>

### Attribution & Customization
* **Original Source:** The baseline architecture and core logic for the synchronization function were adapted from [cudeso/misp2sentinel](https://github.com/cudeso/misp2sentinel).
* **Custom Tweaks:** I refactored and modified portions of the code to handle environment-specific authentication, adjust indicator parsing thresholds, and ensure seamless execution within my Azure Function App architecture.
