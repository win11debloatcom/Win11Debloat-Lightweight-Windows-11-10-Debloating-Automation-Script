# Win11Debloat: Lightweight Windows 11 & 10 Debloating Automation Script

Modern desktop operating systems come pre-loaded with an extensive collection of utility software, consumer-facing applications, background update services, and telemetry modules. While some of these tools offer undeniable utility to specific user segments, many individuals find that a fresh installation of Windows 11 feels surprisingly sluggish right out of the box. Background tasks consume system memory, central processing unit (CPU) cycles, and disk access pathways, leading to degraded performance during resource-intensive tasks such as gaming, video rendering, and software development.

Addressing these operating system inefficiencies requires a direct and methodical approach to system optimization. The open-source community created https://win11debloat.org/ to serve as a lightweight, open-source PowerShell script capable of stripping away unnecessary pre-installed applications, halting intrusive telemetry services, and removing interface clutter without breaking core operating system functionality.

<img width="1359" height="629" alt="image" src="https://github.com/user-attachments/assets/2a923413-196a-465a-b451-c68044b41b95" />


---

## What Is Win11Debloat?

[Win11Debloat](https://win11debloat.org/) is an open-source, command-line automation script created specifically for Windows 11 and Windows 10 environments. Rather than relying on heavy third-party software packages, standalone compiled executables, or cluttered graphical user interfaces, it runs natively within the default Windows PowerShell console. 

This native execution model offers critical advantages for system administrators, security researchers, and privacy-conscious users. Because the script consists of human-readable PowerShell commands, every line of code can be audited prior to execution. Users retain complete transparency regarding which registry keys are modified, which services are stopped, and which packages are removed from the host machine.

---

## Core Capabilities and Functional Modules

### 1. App & Bloatware Removal
Fresh Windows installations frequently contain pre-provisioned Universal Windows Platform (UWP) apps and Microsoft Store packages that run active background updater processes. The script identifies and removes these unneeded applications, including Cortana, Xbox background integrations, Microsoft 365 Business companion tools, OneDrive, and Microsoft Edge. Clearing these packages frees up valuable local drive space and stops persistent background network requests.

### 2. Telemetry & Privacy Hardening
User privacy remains a central focus of modern system debloating. Win11Debloat limits host machine data tracking by systematically disabling core Windows telemetry protocols, diagnostic data collection pipelines, feedback reminders, and targeted behavioral advertising features. Halting these services reduces background processing overhead while restricting external data collection.

### 3. Interface & Search Optimization
The tool cleans up the Windows visual interface to create a minimalist, distraction-free desktop environment. Key optimizations include:
* Disabling the Windows 11 Taskbar Widgets and integrated Chat icons.
* Removing the "Start recommended" section on newer Windows 11 builds (Build 26200+).
* Stripping Bing search integrations, Bing AI prompts, and Cortana from the local Windows search bar, delivering faster local file search results without web-query delay.
* Removing unwanted default context menu entries and hiding legacy folders like 3D Objects.

### 4. Advanced Execution Options
Recent updates introduced functional enhancements such as the `-NoRestartExplorer` execution flag. This parameter prevents the Windows File Explorer shell from forcibly restarting during execution, ensuring that automated scripts run smoothly in headless environments or background deployment scripts.

---

## Operational Safety, Revertibility, and System Recovery

Modifying system-level services and registry entries carries inherent risks if executed improperly. To prevent system instability, Win11Debloat prioritizes non-destructive modifications and full revertibility.

Before making structural changes to the operating system, the script automatically creates a standard Windows System Restore Point alongside dedicated registry backups. If a user accidentally removes a required application or needs to restore a specific service for corporate compliance, the modifications can be rolled back safely. Furthermore, uninstalled UWP applications can be reacquired at any time directly through the official Microsoft Store platform.

<p align="center">
<img width="777" height="723" alt="bbc0140c2a4541b2863e5126c5d2170c" src="https://github.com/user-attachments/assets/096e7ec1-16d5-423b-911c-4f9a6b09030a" />

---

## Conclusion

Win11Debloat provides a practical, safe, and highly efficient solution for reclaiming hardware performance and data privacy on Windows 11 and 10 operating systems. By converting complex optimization procedures into a simple, auditable PowerShell script, it empowers users to strip away unnecessary bloatware, disable telemetry, and create a fast, streamlined computing workspace tailored to their exact specifications.
