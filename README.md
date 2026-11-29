<!-- ====================== HERO ====================== -->
<div align="center">
  <img src="Images/cover1.png" alt="MwarandusLab" width="100%">
</div>

<h1 align="center">MwarandusLab 🧪</h1>

<div align="center">
  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&center=true&vCenter=true&width=820&lines=Embedded+Systems+%7C+IoT+%7C+Product+Engineering;From+firmware+and+PCBs+to+web%2C+mobile+%26+the+cloud;Building+real+products+for+Africa+%F0%9F%8C%8D;250%2B+projects+delivered+%E2%80%94+and+counting" alt="Typing SVG">
  </a>
</div>

<p align="center">
  <b>A Nairobi-based engineering lab that takes ideas from schematic to shipped product</b> —<br>
  firmware, electronics, web &amp; mobile apps, and the cloud backends that tie them together.
</p>

<div align="center">

[![Website](https://img.shields.io/badge/Website-mwaranduslabs.com-0A66C2?style=for-the-badge&logo=google-chrome&logoColor=white)](https://www.mwaranduslabs.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kheri_Mwarandu-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](http://www.linkedin.com/in/kheri-mwarandu-9a054319a/)
[![X](https://img.shields.io/badge/X-@MwarandusLab-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/MwarandusLab)
[![Email](https://img.shields.io/badge/Email-info@mwaranduslabs.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:info@mwaranduslabs.com)
[![Profile Views](https://komarev.com/ghpvc/?username=MwarandusLab&style=for-the-badge&color=6f42c1&label=PROFILE+VIEWS)](https://github.com/MwarandusLab)

</div>

---

## 👋 About

**MwarandusLab** is a full-stack product-engineering lab led by founder **Mwarandu Kheri Kisia**. We don't stop at one layer of the stack — we design the circuit board, write the firmware that runs on it, build the app people actually touch, and ship the cloud service behind it. That end-to-end reach is how we turn a rough idea into a product running in the field.

- 🔧 **Hardware → Cloud, one team** — ESP32 / Raspberry Pi / STM32 firmware, PCB design, Django/Postgres backends, React &amp; React Native / Flutter / Electron front ends.
- 💳 **Built for the local market** — deep **M-Pesa** integrations, offline-first designs for unreliable power &amp; connectivity, and Wi-Fi/GSM failover.
- 🚀 **250+ projects delivered** across firmware, web, mobile, PCB design and systems integration.
- 🌍 **International partners** — local production &amp; manufacturing partner for **VectorCam** (🇺🇸 USA) and R&amp;D partner for **Jikopawa**'s TEG-powered jiko (🇨🇦 Canada).

---

## 🏆 Flagship Projects

Real systems we've designed, built and shipped — the ones with impact.

### 🍽️ aebot — Smart Restaurant &amp; Hotel Operating System
A complete, multi-tenant hospitality platform. A cloud backend streams paid orders over **MQTT** to a fleet of **Raspberry Pi touch tablets** — kitchen, table, reception and waiter devices — each booting straight into its role and syncing order and payment state live. Thermal printing, per-shift logins, and M-Pesa/card payments included.
> **Stack:** Flutter (flutter-pi) · MQTT over TLS · Django · Raspberry Pi fleet
> **Impact:** runs day-to-day operations for restaurants &amp; hotels end to end.

### 🏪 Shop Management System
An **offline-first** desktop POS &amp; business suite for electronics and computer shops that keeps trading through power and internet outages, then syncs across branches when a connection returns. Backed by a licensing, billing and sync server with recurring **M-Pesa** subscriptions.
> **Stack:** Electron + React · SQLite · Django REST + PostgreSQL · M-Pesa (Daraja)
> **Impact:** reliable point-of-sale for retailers where connectivity can't be assumed.

### 🦟 VectorCam — AI Mosquito Surveillance *(🇺🇸 partner)*
We are the **local (Kenya) production &amp; manufacturing partner** for **VectorCam**, a US team building an **AI-enabled mosquito-imaging tool** — a smartphone + 3D-printed lens/light rig for malaria vector surveillance — backed by a full open build guide, bill of materials and printable parts.
> **Stack:** Open hardware · 3D printing · smartphone imaging · [build-vectorcam.org](https://build-vectorcam.org) · [vectorcam.org](https://vectorcam.org)
> **Impact:** supports **public-health / malaria vector** monitoring in the field.

### 🔥 Jikopawa — TEG-Powered Jiko R&amp;D *(🇨🇦 partner)*
**R&amp;D partner** for **Jikopawa**, a Canadian clean-cooking company. We ran the research &amp; development on their **jiko (cookstove)** that uses **thermoelectric generators (TEGs)** — focused on **thermal management** and **power monitoring/characterisation under load and no-load** conditions.
> **Stack:** Thermal management &amp; thermal design · power monitoring (load / no-load) · TEG integration
> **Impact:** validated a reliable TEG-powered cookstove — stable power behaviour across real cooking conditions.

### 💧 Borehole Control Panel
Monitoring &amp; control for **three-phase borehole pumps**: an ESP32-S3 field controller enrolls itself, streams live voltage/current/pump state, and obeys remote start/stop commands — with **Wi-Fi ⇄ GSM** failover and protection thresholds (dry-run, over/under-voltage, overcurrent). Mobile-first dashboard.
> **Stack:** ESP32-S3 + SIM7670 · Django + PostgreSQL · MQTT/HTTPS
> **Impact:** protects water-supply &amp; irrigation infrastructure from pump damage and downtime.

### 🐄 Milk Vending System
An automated **milk dispensing &amp; vending machine** — card/tag-based self-service vending with a real-time monitoring dashboard, user and technician roles, and single- and **dual-tank (Mala)** variants driven by custom Arduino hardware.
> **Stack:** Arduino firmware · Node.js + Socket.IO dashboard · RFID
> **Impact:** unattended, hygienic milk retail for dairies and vendors.

### 🔌 Beba Beggie v3 — EV Charging &amp; Smart Battery-Swap Lockers
Firmware and electronics for the **Beba Beggie** e-mobility platform (v3) — covering **both** sides: **EV charging** (wired &amp; wireless) *and* a **smart charging-locker / battery-swap** system with electronically-locked compartments, keypad/QR access and a GSM-connected backend that authorizes every session.
> **Stack:** ESP32 / STM32 firmware · custom charge-controller PCB · DS2413 electronic locks · SIM800 GSM
> **Impact:** supports **EV adoption** and local charging &amp; battery-swap infrastructure.

### 🏋️ Mosaic — Gym Access &amp; Attendance
A **gym membership, access &amp; attendance** system: RFID/NFC member tags, electromagnetic-lock door control, keyfob provisioning, and **Hikvision** face-recognition integration — so entry and attendance are automatic.
> **Stack:** ESP32-S3 · RFID/NFC + maglock · Hikvision integration
> **Impact:** automated access control and attendance for gyms &amp; facilities.

### 🌸 BeeMultiscent — Smart Scent Diffuser
A **connected fragrance / scent-diffuser** system — app-controlled scheduling, RFID scent cartridges and cloud sync — built during my time as **CTO of BeeMultiscents**.
> **Stack:** ESP32 firmware · Firebase backend · companion app
> **Impact:** smart, programmable ambient-scenting for homes and businesses.

### 📲 TillTrail — Smart Default SMS App for Kenya
A **default SMS app** that does far more than messaging: it reads every **M-Pesa and bank SMS** on the phone and turns them into a live financial picture — **personal and business** transaction analysis that monitors your real financial status from *all* the money moving through your mobile. Everything is processed **on-device**, so your financial data never leaves the phone.
> **Stack:** React Native (Expo) · native Android default-SMS module · on-device SQLite
> **Impact:** automatic M-Pesa + bank bookkeeping and financial monitoring for individuals and businesses in Kenya.

<details>
<summary><b>➕ More products &amp; systems we've built</b></summary>

- **NFC Contact Card Writer** — turns a phone into a self-contained NFC business-card programming station.
- **Hikvision Access &amp; Attendance** — bridges Hikvision access-control hardware into attendance systems.
- **Collaborative Approach, HMIS &amp; more** — web platforms for NGOs and health initiatives.

</details>

---

## 🛠️ Tech Stack

**Embedded &amp; Hardware**
<p>
  <img src="https://skillicons.dev/icons?i=arduino,raspberrypi,cpp,c&perline=10" />
  &nbsp;ESP32 · ESP8266 · STM32 · PIC/AVR · PCB (Proteus, Eagle/KiCad) · MQTT · I²C/SPI/UART · LoRa/GSM
</p>

**Web, Mobile &amp; Cloud**
<p>
  <img src="https://skillicons.dev/icons?i=python,django,js,ts,react,nodejs,flutter,electron,tailwind,html,css&perline=12" />
</p>

**Data, Infra &amp; Tools**
<p>
  <img src="https://skillicons.dev/icons?i=postgres,sqlite,mysql,docker,cloudflare,linux,git,github,figma,vscode&perline=12" />
</p>

---

## 📊 GitHub Stats

<div align="center">

![MwarandusLab's GitHub stats](https://github-readme-stats.vercel.app/api?username=MwarandusLab&count_private=true&show_icons=true&theme=tokyonight&hide_border=true)
![GitHub Streak](https://streak-stats.demolab.com?user=MwarandusLab&theme=tokyonight&hide_border=true)

[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=MwarandusLab&langs_count=10&layout=compact&theme=tokyonight&hide_border=true)](https://github.com/anuraghazra/github-readme-stats)

</div>

---

## 🤝 Let's Build Something

Have an idea that spans hardware, software, or both? From a one-off prototype to a production fleet, we take it from concept to shipped.

<div align="center">

[![Website](https://img.shields.io/badge/🌐_Visit_our_site-mwaranduslabs.com-6f42c1?style=for-the-badge)](https://www.mwaranduslabs.com)
[![Email](https://img.shields.io/badge/✉️_Start_a_project-info@mwaranduslabs.com-D14836?style=for-the-badge)](mailto:info@mwaranduslabs.com)
[![Project Videos](https://img.shields.io/badge/▶️_Watch_project_videos-Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/profile.php?id=100066930931043)

</div>

<div align="center"><sub>⚡ Designed, programmed &amp; shipped in Nairobi, Kenya 🇰🇪</sub></div>
