 <img src="https://flagcdn.com/16x12/us.png" alt="US">  [English (US)](README.md) | <img src="https://flagcdn.com/16x12/br.png" alt="BR">   [Português (BR)](README.pt-br.md)
---
***🛡️ Arch Update Full (Sentinel Protocol)🔄*** **Version 4.3**
<img width="1280" height="832" alt="arch-update-full-banner-preview" src="https://github.com/user-attachments/assets/068fea95-7df6-42c4-8392-85c284138d97" />
---

**An advanced, lightweight, and fully automated maintenance tool built for Arch Linux. It centralizes your updates, performance tweaks, and system integrity checks.**

**Arch-Update-Full: The Elite Update Management Protocol for Arch Linux.
Smart synchronization across Pacman, AUR, Flatpaks, and Snaps, paired with real-time integrity auditing. Absolute automation that packs everything you need for updates and routine maintenance (orphan packages and cache purging), while keeping the ultimate control firmly in your hands.**

---
**🚀 What's New: Arch Update Full v: 4.3**

Highlights of the new automation protocol version:

bugs fixe!

* **Native & Automatic Multilingual Support (`PT-BR`, `EN-US`, `ES-ES`):**
  * Automatically detects the operating system's locale (`LC_ALL`, `LANGUAGE`, `LC_MESSAGES`, `LANG`, plus direct `locale.conf` parsing in the Sentinel daemon), with smart fallback to English.
  * Eliminates duplicate `[LANG: PT-BR]` / `[LANG: EN-US]` lines — the terminal now cleanly displays only your active language.

* **Real-Time Progress Bars (No more "frozen terminal" guesswork):**
  * **Mirror Optimization (Reflector):** Live progress bar (`0%` to `100%`) tracking each tested mirror, followed by a ranked list showing real latency in `ms` (via ICMP ping with TCP fallback via `curl`).
  * **Pacman Synchronization:** Clear 4-stage tracking from lock verification to completion.
  * **System Integrity Audit (`pacman -Qkk`):** Smooth `0%` to `100%` progress bar with `(current/total)` package counters and live display of the package currently being checked.

* **Full Transparency in Orphan & Cache Cleanup:**
  * **Orphaned Packages:** Detailed preview before removal using `pacman -Rs --print`, separating direct orphans from cascading unused dependencies, complete with package names, versions, and total count.
  * **Package Cache (`paccache`):** Displays disk usage before and after cleanup (`du -sh`) and lists the exact outdated packages queued for removal.

* **Refreshed Visual Identity:**
  * New, cleaner minimalist official icon for v4.3.
  * Pure-Bash boxes and dividers aligned without unnecessary subshells.

---

**💡 Post-Update Note**
After updating the package via AUR/pacman, run the main script once in your terminal to complete the automatic Sentinel migration or open app desktop.

**​⚜️ Sentinel Module (Smart Notifications):**

Introduction of the dynamic visual alert system with exclusive beacon icons across three levels:
**(The notification button waits 37 minutes before closing as "ignored by the operator"!)**

**🔷 Blue Beacon: Routine updates (low volume).**

**🔶 Yellow Beacon: Moderate volume of pending packages.**

**🔴 Red Beacon Refactored Red Lighthouse: The Red Lighthouse icon is now triggered strictly by package accumulation (= + 34 pending packages), establishing a much clearer alert hierarchy**

**🐧 New Special Icon & Refined Lighthouse Logic:** New Tux with Tools Icon: Added a dedicated notification featuring Tux holding a gear and wrench, exclusively reserved for Kernel and GPU Driver updates.

**⚡ Official Pikaur Support:**
Alongside yay and paru, the script now features complete native integration for the pikaur helper, expanding compatibility for AUR users.

**🧱 Modular Architecture & Isolated Sentinel:**
* Module Decoupling: The Sentinel mode has been separated from the main script into its own dedicated binary (arch-update-full-sentinela), drastically reducing the footprint of the interactive script.

* Race Condition Elimination: Completely eliminates execution conflicts between the user interface and background automated checks.

* Optimized Ghost Operation: The Sentinel runs every 3 hours via systemd --user in total background mode without requiring sudo, triggering notifications only when pending updates exist.

* Self-Healing Mechanism: The main script automatically detects legacy systemd configurations and silently updates the service and timer files to the new path upon its first post-update run.

**📰 Integrated Arch Linux News:**
Now you can read the latest official Arch Linux news directly through the terminal inside arch-update-full, ensuring you know about manual interventions before updating.

✅ **ShellCheck Certified: 100% validated code**. Zero syntax and logic errors, ensuring maximum stability in Bash.

---
**📦 Installation (AUR): Arch Update Full is available on the AUR. This is the recommended installation method to keep the software always updated.**
---

**👉 Package link on AUR: https://aur.archlinux.org/packages/arch-update-full**

### 🚀 **Quick Installation (AUR Helpers)**
**Choose your preferred AUR helper to automatically sync and install the package:**

 **➡ Install utilizing Yay:** 
```bash
yay -S arch-update-full
```
 **➡ Install utilizing Paru**
```bash
paru -S arch-update-full
```
 **➡ Install utilizing Pikaur:**
```bash
pikaur -S arch-update-full
```

---
# **Protocol Architecture (Core Functions)**
**🛡️ Arch Update Full: Sentinel Protocol (V:4.3)**

arch-update-full has evolved from a simple script into an autonomous maintenance ecosystem. It now executes a rigorous sequence of 16 intelligence and integrity layers, ensuring your Arch Linux remains at the absolute cutting edge of performance and security:

### 🚀 Integrity & Intelligence Layers 

1. **Sentinel Mode (Silent Interception)**: Background monitoring powered by Systemd User Timers. The system silently checks for updates **every 3 hours** and dispatches native alerts via libnotify only when new packages are available.

2. **Dynamic Auto-Installation:** The script features self-configuring logic. Upon execution, it validates its own persistence within the system, ensuring the Sentinel service remains permanently active, regardless of the installation directory.

3. **Mirror Optimization (Reflector):** Dynamically optimizes the *mirrorlist* targeting the 5 fastest, most up-to-date HTTPS servers to maximize your download bandwidth.

4. **Integrity & Core Sync (Pacman):** Performs a deep synchronization of the official repositories and updates critical system core packages.

5. **AUR Intelligence Hub:** Automated discovery of *AUR Helpers*. Features native, intelligent support for **Yay**, **PikAur** or **Paru**, allowing you to choose your update engine on the fly.

6. **Universal Sandbox Update:** Full synchronization of isolated sandbox applications via **Flatpak** and universal packages via **Snapd**, ensuring no sector of the system falls behind.

7. **Disk Integrity Reserve:** Pre-update disk space auditing. If your SSD drops below 5GB of free space, the script executes an emergency purge or aborts the process entirely to prevent data corruption.

8. **Core Audit (Kernel & Driver Check):** Real-time scanning of Pacman logs to flag critical changes to **Nvidia**, **AMD** drivers, the **Linux Kernel**, **Mesa**, or **Systemd**.

9. **Orphan & Cache Purge:** Locates and sweeps away residual dependencies (orphans) while stabilizing the package cache—retaining the last 3 versions via `paccache`, `paccache -r`, and `pacman -Sc`—to preserve your SSD’s lifespan.

10. **Sentinel Logs (FIFO Rotation):** A telemetry setup utilizing rotating logs. The script retains only the last 13 update sessions, ensuring a reliable debugging history without hoarding storage space.

11. **Universal Notification Protocol:** Upon completing the maintenance loop or detecting an update (Sentinel Ghost Mode), the script dispatches a desktop alert via `libnotify`. This guarantees that across **any interface or Desktop Environment (DE)**—even if you are on another workspace or locked in on your studies—you get instant confirmation that the **Sentinel** has finished its run, detected updates, and successfully written the logs.

12. **Interactive Notifications ((Sentinel Mode NOW with custom notification icons)): The background daemon now fires up a smart visual alert featuring a "Click to Launch App" button. Clicking it instantly triggers the native .desktop launcher, spawning the terminal right in front of you.** 
    
13. **Telemetry System (Logs)**
The protocol manages two independent log streams:
**~/.logs_arch_update_full/:** Complete history of manual sessions (13-version retention).
**~/.logs_sentinel_check/:** Technical logs tracking the Sentinel’s routine rounds (3-version retention).

14. **ShellCheck Validation (Quality Certification)** The Standard: The entire codebase went through the ShellCheck gauntlet and emerged with zero errors. Result: This ensures the Bash syntax is pristine, variables are safely quoted, and there is absolutely zero risk of silent failures due to malformed commands. It's a completely bulletproof codebase.

15. **Smart Connectivity Gatekeeper:** Network testing has been significantly upgraded. The protocol now runs a primary ping against your local mirrors. If there is no response, a secondary fallback attempt is made directly to archlinux.org before aborting the operation.

16. **Hybrid AUR Updates: Absolute control is back in your hands. You can now choose your preferred operational mode on the fly when updating the AUR:**
**Automatic: Executes a rapid, hands-off update (--noconfirm).**
**Manual: An interactive mode where you can audit PKGBUILDs and confirm changes step-by-step ([!] defaults to manual mode as a safety fallback in case of user typos).**

---

**Smart Notifications**

---

<img width="533" height="205" alt="novanotificação" src="https://github.com/user-attachments/assets/6e6c81ab-ea9e-4f29-ae3e-13d549d2ff06" />
<img width="438" height="156" alt="novanotificação2" src="https://github.com/user-attachments/assets/ac1a28f9-8c73-426a-9686-d4729b21954c" />

---
**Real-time desktop alerts regarding the availability of new updates and immediate confirmation upon completing the maintenance protocol.**

**Icon usage logic:**

<img width="1200" height="896" alt="novo funcionamento arch " src="https://github.com/user-attachments/assets/13c33f4a-e982-4d57-807a-fe0b48a6b256" />

---
## **UI & Visuals**
**CLI: Neon Blue aesthetics featuring detailed logs and a custom signature.**

**Menu: Native desktop integration through a custom application shortcut.**

### **⚡ Sentinel Protocol in Action :**
---

<img width="1146" height="829" alt="1" src="https://github.com/user-attachments/assets/464d51ef-32a8-468f-b146-3df045eed4cb" />
<img width="1146" height="829" alt="2" src="https://github.com/user-attachments/assets/afae8c0e-14d1-42b2-85ce-927908c1c278" />
<img width="1146" height="829" alt="3" src="https://github.com/user-attachments/assets/89507e40-e01a-42b3-a555-a8c7d9e0c245" />
<img width="1146" height="829" alt="4" src="https://github.com/user-attachments/assets/e63f1226-98d9-48a4-92e0-1a496df657b7" />
<img width="1146" height="829" alt="5" src="https://github.com/user-attachments/assets/8361283c-cd5c-4b50-98ab-7ede2a0ca53f" />
<img width="1146" height="829" alt="6" src="https://github.com/user-attachments/assets/98b87b58-cc38-4bcc-ad40-3b951dee0c26" />
<img width="1146" height="829" alt="7" src="https://github.com/user-attachments/assets/e9adb70d-2b2b-497a-a897-edf46e1c403e" />
<img width="1146" height="829" alt="8" src="https://github.com/user-attachments/assets/534515eb-9949-4f32-931d-7bf6b2b7a46f" />
<img width="1146" height="829" alt="9" src="https://github.com/user-attachments/assets/eb46333f-8b17-4143-9bf8-1124f84446e4" />

https://github.com/user-attachments/assets/024229fd-41d5-4d78-8261-c39925fecca3

### **🚀 System Menu**
---

<img width="1024" height="1024" alt="arch nova" src="https://github.com/user-attachments/assets/2e10924d-d20f-43fe-a841-0e27ce2c2571" />


### **📁 Log File Location: /home/$USER/.** (~/.logs_arch_update_full/  &  ~/.logs_sentinel_check/)
---
<img width="325" height="180" alt="pasta de logs" src="https://github.com/user-attachments/assets/ca450a3c-da95-4c5f-a6ba-e4d972e9030e" />
<img width="2012" height="1288" alt="logs script completo" src="https://github.com/user-attachments/assets/e06d5d27-fa6b-4eb0-9aca-21aee2b79419" />
<img width="2012" height="1288" alt="logs do sentinela" src="https://github.com/user-attachments/assets/dc240133-891a-4e14-acfe-2499b38520e0" />


---
**⚠️ WE HIGHLY RECOMMEND INSTALLING VIA THE AUR PACKAGE⚠️**

***...but if you prefer doing it manually...***

**How to Install Manually:**
---

**➡ To use the script as a native command and get the shortcut in your applications menu, run the following commands:**
```bash
git clone https://aur.archlinux.org/arch-update-full.git
cd arch-update-full
makepkg -si
```
---

### 

Created By: **Gustavo Gianeli(𝕿𝖍𝖊 S𝖊𝖛𝖊𝖓𝖙𝖍)**"

---


**Project Focus:** Shell Automation for Arch Linux Maintenance and Auditing.

**Author:** Gustavo Gianeli (The Seventh)


**⚠️ ​Language & Transparency Log: This documentation was originally created by me in Portuguese. Since I am a Computer Science student and currently an English beginner, about 80% of this README was translated and verified with AI assistance, then fully reviewed and adjusted by myself. Using technology every day to reach a global audience !⚠️**
