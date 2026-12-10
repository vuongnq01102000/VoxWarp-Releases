<div align="center">

# VOXWARP

**Reverse swells and tempo-synced vocal chops, rendered offline and dropped straight onto your timeline.**

[![Latest release](https://img.shields.io/github/v/release/vuongnq01102000/VoxWarp-Releases?label=release&color=1ec8e6&style=for-the-badge)](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/vuongnq01102000/VoxWarp-Releases/total?color=f2a541&style=for-the-badge)](https://github.com/vuongnq01102000/VoxWarp-Releases/releases)
<br>
![macOS](https://img.shields.io/badge/macOS_11+-AU_%7C_VST3-232933?style=flat-square&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_10%2F11_x64-VST3-232933?style=flat-square&logo=windows&logoColor=white)
![Universal](https://img.shields.io/badge/Apple_Silicon_%2B_Intel-Universal-232933?style=flat-square)
![Languages](https://img.shields.io/badge/UI-English_%7C_Ti%E1%BA%BFng_Vi%E1%BB%87t-232933?style=flat-square)

<img src="assets/ui_overview.png" alt="The VoxWarp plugin window: header, waveform screen, CHOP ENGINE panel and bottom bar" width="880">

[**🌐 Website**](https://vuongnq01102000.github.io/VoxWarp-Releases/) · [**Download**](#download) · [**Features**](#features) · [**Quick start**](#quick-start) · [**Install**](#installation) · [**Tiếng Việt**](#tiếng-việt)

</div>

---

## What it does

Insert VoxWarp on a vocal track, **capture** a phrase (or drop a WAV), **swipe** over the syllable you want, and VoxWarp renders two effects from it:

| | |
|---|---|
| 🟧 **REVERSE SWELL** | A reverse-reverb "suck-in" that climaxes exactly on the bar line. |
| 🟦 **CHOP ENGINE** | Tempo-synced stutter chops: a lead-in that builds into the phrase, or a tail that echoes after it. |

Audition the result inside the plugin, then **drag it into your DAW as a 24-bit WAV**. Every export is bar-aligned: drop it on any bar start and the phrase lands on the downbeat. No bouncing, no nudging, no automation.

## Download

> [!NOTE]
> Every file is on the [**latest release page**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest). The links below point to version 1.0.0.

| | File | For |
|---|---|---|
| 🍎 | [**VoxWarp_v1.0.0_macOS_Installer.pkg**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/download/v1.0.0/VoxWarp_v1.0.0_macOS_Installer.pkg) | macOS 11+, Apple Silicon and Intel: AU + VST3 |
| 🪟 | [**VoxWarp_v1.0.0_Windows_Installer.exe**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/download/v1.0.0/VoxWarp_v1.0.0_Windows_Installer.exe) | Windows 10 / 11, 64-bit: VST3 |
| 🗜️ | [VoxWarp_v1.0.0_Windows_VST3.zip](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/download/v1.0.0/VoxWarp_v1.0.0_Windows_VST3.zip) | Windows without the installer |
| 📘 | [User manual (English, PDF)](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/download/v1.0.0/VoxWarp_User_Manual_EN.pdf) | Included in both installers |
| 📗 | [Hướng dẫn sử dụng (Tiếng Việt, PDF)](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/download/v1.0.0/VoxWarp_User_Manual_VI.pdf) | Có sẵn trong cả hai bộ cài |

## Features

<table>
<tr>
<td width="50%" valign="top">

### 🟦 CHOP ENGINE
- **LEAD-IN** chops right before the phrase, or **TAIL** chops after it
- **SELECTION** repeats the highlighted word; **GRID CHOP** slices 1/4 to 1/32 and triplets
- 1–16 **REPEATS**, **GATE** 25–100 %, **BUILD** from −14 dB into the phrase
- 8-step **PATTERN**: ON / ACCENT (+3 dB) / REST
- **PITCH** ±12 st with RAMP, envelope-preserving **FORMANT** ±12 st
- FWD / REV / PING-PONG, **TAPE STOP**, PHONE, AUTO-PAN, SWELL SEND, MIX

</td>
<td width="50%" valign="top">

### 🟧 REVERSE SWELL
- A reverse reverb that always ends **exactly on the anchor**
- 1/4, 1/2, 1 or 2 bar swells at the host tempo
- **HEAD** mode: only the first 140 ms of the word feeds the reverb, so the next word never bleeds in
- SIZE, TONE, WIDTH up to 150 %, tempo-locked **TREMOLO**
- **DUCK** pulls the climax down right where the vocal enters
- Swell-only export that ends at the climax, or the swell running into the dry vocal

</td>
</tr>
</table>

<p align="center">
  <img src="assets/ui_chop_engine.png" alt="CHOP ENGINE panel" width="49%">
  <img src="assets/ui_reverse_swell.png" alt="REVERSE SWELL panel" width="49%">
</p>

**And around them:**

- 🎯 **Bar-aligned export.** The dry vocal (or the swell climax) lands on the downbeat.
- 🎧 **AUTO-PREVIEW.** Release a knob and you hear the new render about 25 ms later. Press `SPACE` to play it again; right-click the selection to hear the dry syllable.
- 🎚️ **Clean output.** OUT GAIN with a 4× oversampled soft clipper keeps every export under −0.3 dBFS.
- 💾 **12 factory presets** (UK Rap, Trap, Octave Riser, Hyperpop, Chopped & Screwed…) plus your own user presets.
- 🛡️ **Real-time safe.** Rendering runs on a background thread; the audio thread only plays back and records, with no memory allocation.
- 🌐 **English | Tiếng Việt.** Switch the whole interface with the `EN | VI` pill.

## Quick start

1. **CAPTURE / DROP WAV.** Click **CAPTURE** and play the vocal (up to 15 s), or drop a WAV, AIFF or FLAC file onto the screen. The first phrase is selected for you.
2. **SWIPE TO SELECT.** Drag across the waveform to choose the syllable. The **amber handle** is the export's downbeat.
3. **TWEAK & LISTEN.** Pick a preset, turn the knobs; AUTO-PREVIEW plays every change.
4. **DRAG TO DAW.** Drag the **DRAG TO DAW** pad onto a bar line in your arrangement. Done.

## Installation

| | macOS | Windows |
|---|---|---|
| **System** | macOS 11 Big Sur or later | Windows 10 or 11, 64-bit |
| **Processor** | Apple Silicon or Intel (Universal Binary) | x64 |
| **Formats** | Audio Unit + VST3 | VST3 |
| **Installs to** | `/Library/Audio/Plug-Ins/Components/` and `/Library/Audio/Plug-Ins/VST3/` | `C:\Program Files\Common Files\VST3\` |

> [!IMPORTANT]
> The installers are not yet signed by Apple or Microsoft, so your system will warn you the first time.
> - **macOS:** right-click the `.pkg` and choose **Open**, or go to **System Settings → Privacy & Security → Open Anyway**.
> - **Windows:** in the SmartScreen window click **More info → Run anyway**.
>   With the zip instead, unzip it, right-click `Install_VoxWarp.bat` and choose **Run as administrator**.

**After installing,** restart or rescan your DAW:

- **Logic Pro / GarageBand:** Audio Units → VoxWarp Audio → VoxWarp. If it is missing: Settings → Plug-in Manager → Reset & Rescan Selection.
- **FL Studio:** Options → Manage plugins → Find installed plugins.
- **Ableton Live:** Settings → Plug-Ins → enable Audio Units / VST3 system folders → Rescan.
- **Others:** rescan the VST3 folder.

Works with Logic Pro, GarageBand, FL Studio, Ableton Live, Reaper, Studio One, Cubase, Bitwig and other AU / VST3 hosts.

## Tiếng Việt

<img src="assets/ui_vietnamese_guide.png" alt="Giao diện VoxWarp bằng tiếng Việt với hướng dẫn nhanh" width="100%">

**VoxWarp** tạo hiệu ứng **reverse swell** (reverb ngược "hút vào") và **chop** giọng theo nhịp từ một câu hát. Kết quả được render sẵn, căn đúng ô nhịp, và bạn chỉ cần **kéo thả file WAV 24-bit vào DAW**.

- **Tải về:** chọn bộ cài cho [macOS](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/download/v1.0.0/VoxWarp_v1.0.0_macOS_Installer.pkg) hoặc [Windows](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/download/v1.0.0/VoxWarp_v1.0.0_Windows_Installer.exe) ở bảng [Download](#download).
- **Giao diện tiếng Việt:** bấm nút **EN | VI** ở góc trên bên phải của plugin. Tên các nút điều khiển (PITCH, FORMANT…) giữ nguyên tiếng Anh.
- **Cảnh báo khi cài:** bộ cài chưa được Apple / Microsoft ký số. Trên macOS, chuột phải vào file `.pkg` → **Open**. Trên Windows, bấm **More info → Run anyway**.
- **Hướng dẫn đầy đủ:** [VoxWarp_User_Manual_VI.pdf](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/download/v1.0.0/VoxWarp_User_Manual_VI.pdf) (cũng được cài kèm plugin).

---

<div align="center">
<sub>VoxWarp 1.0.0 · AU (macOS) · VST3 (macOS, Windows) · 44.1–96 kHz · 24-bit WAV export</sub>
</div>
