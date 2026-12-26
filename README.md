### Site Reliability Engineer · Systems, Embedded & Automotive Open Source

I'm Fabien, a Site Reliability Engineer from France. By day I work on cloud infrastructure and reliability; the rest of the time I build embedded systems, automotive software platforms, track telemetry hardware, and open-source developer tools.

<p>
  <a href="https://www.linkedin.com/in/fpoussin/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:fabien.poussin@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/sponsors/fpoussin"><img src="https://img.shields.io/badge/GitHub_Sponsors-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
  <a href="https://ko-fi.com/fpoussin"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?style=flat-square&logo=kofi&logoColor=white" alt="Ko-fi"></a>
</p>

---

### What I'm Building

#### [NBTFoundry](https://github.com/NBTFoundry) · [Website](https://nbtfoundry.github.io) · [Google Play](https://play.google.com/store/apps/details?id=org.nbtfoundry.manager) · [App Store](https://apps.apple.com/app/id6842500882)

An open-source application platform and C++11 SDK for BMW, MINI, and Toyota GR Supra head units (iDrive 6 / NBT Evo, with beta support for NBT and EntryNav2). **[NBT Manager](https://github.com/NBTFoundry/manager)** runs natively on the head unit with signed installs and automatic rollback, paired with an Android/iOS **[phone app](https://github.com/NBTFoundry/mobile-app)**, a Rust **[desktop installer](https://github.com/NBTFoundry/installer)**, a clean-room **[QNX 6.5 simulator](https://github.com/NBTFoundry/simulator)**, and apps including [Android Auto](https://github.com/NBTFoundry/nf-android-auto), [live engine gauges](https://github.com/NBTFoundry/nf-gauges), [fault-code diagnostics](https://github.com/NBTFoundry/nf-diagnostics), [Home Assistant bridge](https://github.com/NBTFoundry/nf-ha-bridge), [Doom](https://github.com/NBTFoundry/nf-doom), retro emulators, and [community apps](https://github.com/NBTFoundry/community-apps).

<p align="center">
  <a href="https://nbtfoundry.github.io">
    <img src="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/gauges-demo.webp" width="100%" alt="Live engine gauges running on a BMW iDrive screen via NBT Manager">
  </a>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://cornera.net">Cornera Mako</a> · <a href="https://github.com/cornera-org/mako-releases">Releases</a> · <a href="https://github.com/cornera-org/mako-sim">mako-sim</a> · <a href="https://github.com/cornera-org/awboot">awboot</a></h4>
      <a href="https://cornera.net">
        <img src="https://raw.githubusercontent.com/cornera-org/cornera-org.github.io/main/site/assets/img/og.png" width="100%" alt="Cornera Mako lap timer and datalogger">
      </a>
      <p>
        Trackside lap timer and 1000 Hz datalogger for motorcycles, cars, and karts (in development — prototype on the bench). Dual-processor design (embedded Linux + MCU power management) with a 4" sunlight-readable transflective display, eight shift lights, and signed A/B rollback updates.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://studio.cornera.net">Cornera Studio</a> · <a href="https://github.com/cornera-org/studio">GitHub</a> · <a href="https://github.com/cornera-org/studio/releases">Releases</a></h4>
      <a href="https://studio.cornera.net">
        <img src="https://raw.githubusercontent.com/cornera-org/cornera-org.github.io/main/site/assets/img/og-studio.png" width="100%" alt="Cornera Studio lap and telemetry analysis interface">
      </a>
      <p>
        Free, open-source (GPL-3.0) lap and telemetry analyzer built in Rust, Tauri, React, and WebAssembly for Linux, Windows, macOS, and offline browser use. Compares laps, corners, and channels from the Mako alongside AiM (XRK/XRZ), Alfano, CSV, GPX, VBO, and Assetto Corsa replays.
      </p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="45%" valign="middle">
      <a href="https://github.com/fpoussin/solidcraft-kicad">
        <img src="https://media.githubusercontent.com/media/fpoussin/solidcraft-kicad/master/docs/images/pcb-assembly.png" width="100%" alt="KiCad PCB imported into SolidCraft with copper traces, silkscreen, and 3D component models">
      </a>
    </td>
    <td width="55%" valign="top">
      <h4><a href="https://github.com/fpoussin/solidcraft-kicad">solidcraft-kicad</a> · <a href="https://solidcraft.io">SolidCraft</a></h4>
      <p>
        Fast native Rust KiCad PCB importer and bidirectional sync plugin (<b>Import</b>, <b>Pull from KiCad</b>, <b>Push to KiCad</b>) for <a href="https://solidcraft.io">SolidCraft</a>. Builds self-contained coloured 3D assemblies with copper traces, silkscreen, plated pads, and independently movable components—alongside upstream contributions to <a href="https://github.com/tangency-labs/solidcraft">tangency-labs/solidcraft</a>.
      </p>
    </td>
  </tr>
</table>

---

### Other Open Source

| Project | Description | Stack |
| --- | --- | --- |
| [**ChibiOS-Contrib**](https://github.com/ChibiOS/ChibiOS-Contrib) | Maintainer for community ports, drivers, and extensions of the ChibiOS RTOS | C · STM32 · RTOS |
| [**QtUsb**](https://github.com/fpoussin/QtUsb) | Cross-platform USB library module for Qt | C++ · Qt · libusb |
| [**appwrite-helm**](https://github.com/fpoussin/appwrite-helm) | Helm chart repository for deploying Appwrite on Kubernetes | Helm · Kubernetes |
| [**pcb2jlc**](https://github.com/fpoussin/pcb2jlc) | Scripts to generate JLCPCB assembly BOM and placement files from EDA tools | Python · KiCad |
| [**ubuntu-mainline-build**](https://github.com/fpoussin/ubuntu-mainline-build) | Automated Ubuntu mainline Linux kernel downloader and builder with custom patches | Python · Linux |

---

### Core Stack

| Area | Technologies |
| --- | --- |
| **Cloud & Infrastructure** | AWS · Kubernetes · Helm · Terraform · Linux · Docker · GitHub Actions |
| **Systems & Embedded** | C · C++ · Rust · Go · Embedded Linux (Buildroot) · QNX · ChibiOS · STM32 / ARM · CAN |
| **Apps & Interfaces** | TypeScript · React / React Native · Tauri · WebAssembly · LVGL · Qt · Python |
| **Hardware & CAD** | KiCad · SolidCraft · 3D enclosure design · PCB bring-up |
