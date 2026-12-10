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

[**🌐 Website**](https://vuongnq01102000.github.io/VoxWarp-Releases/) · [**Download**](#download) · [**Features**](#features) · [**Quick start**](#quick-start) · [**Install**](#installation) · [**Tiếng Việt: cài đặt**](#hướng-dẫn-cài-đặt)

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
> These links always download the **latest version**. Release notes and earlier versions are on the [**Releases page**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases).

| | File | For |
|---|---|---|
| 🍎 | [**macOS installer (.pkg)**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_macOS_Installer.pkg) | macOS 11+, Apple Silicon and Intel: AU + VST3 |
| 🪟 | [**Windows installer (.exe)**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_Windows_Installer.exe) | Windows 10 / 11, 64-bit: VST3 |
| 🗜️ | [Windows VST3 (.zip)](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_Windows_VST3.zip) | Windows without the installer |
| 📘 | [User manual (English, PDF)](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_User_Manual_EN.pdf) | Included in both installers |
| 📗 | [Hướng dẫn sử dụng (Tiếng Việt, PDF)](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_User_Manual_VI.pdf) | Có sẵn trong cả hai bộ cài |

> ⭐ **Tried VoxWarp?** [Write a review](https://github.com/vuongnq01102000/VoxWarp-Releases/issues/new?template=review.yml): it appears on the [website](https://vuongnq01102000.github.io/VoxWarp-Releases/#community).
> Đã dùng VoxWarp? [Viết đánh giá](https://github.com/vuongnq01102000/VoxWarp-Releases/issues/new?template=review.yml) để hiện trên trang web.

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
| **Formats** | Audio Unit + VST3 | VST3 (64-bit hosts) |
| **Installs to** | `/Library/Audio/Plug-Ins/Components/` and `/Library/Audio/Plug-Ins/VST3/` | `C:\Program Files\Common Files\VST3\` |

> [!IMPORTANT]
> VoxWarp is not yet signed by Apple or Microsoft. That is why macOS and Windows warn you the first time:
> the warning means "this file has no paid developer signature", not that a virus was found.
> Download VoxWarp **only from this page**, then follow the steps below to open it.

### 🍎 macOS

1. Download the [**macOS installer**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_macOS_Installer.pkg).
2. Double-click `VoxWarp_macOS_Installer.pkg` in your **Downloads** folder.
3. Click **Continue → Install** and enter your Mac password.
4. Quit and reopen your DAW. VoxWarp is listed under **Audio Units → VoxWarp Audio → VoxWarp** and in the VST3 list.

#### If macOS blocks the installer

You will see *"Apple could not verify 'VoxWarp_macOS_Installer.pkg' is free of malware"* or *"…cannot be opened because it is from an unidentified developer"*. Click **Done** (not *Move to Trash*), then use **one** of these:

**A. System Settings** (every macOS version, the only click-through on macOS 15 Sequoia and later)
1. Open the **Apple menu → System Settings → Privacy & Security**.
2. Scroll down to **Security**. You will see *"'VoxWarp_macOS_Installer.pkg' was blocked to protect your Mac"*.
3. Click **Open Anyway**, enter your password, then click **Open Anyway** once more. The installer starts.

> The **Open Anyway** button only appears for about an hour after you tried to open the file. If it is missing, double-click the `.pkg` again first.

**B. Right-click** (macOS 14 Sonoma and earlier)
- Hold **Control** and click the `.pkg` (or right-click it) → **Open** → **Open**.

**C. Terminal** (always works)
- Open **Terminal** (Applications → Utilities), paste this line, press **Return** and type your Mac password (nothing is shown while you type):
  ```sh
  sudo installer -pkg ~/Downloads/VoxWarp_macOS_Installer.pkg -target /
  ```
  If your file has a different name (for example `VoxWarp_v1.0.0_macOS_Installer.pkg`), type `sudo installer -pkg ` and then drag the file into the Terminal window to paste its path, followed by ` -target /`.

<details>
<summary><b>macOS: the DAW does not show or load VoxWarp</b></summary>

- **Logic Pro / GarageBand:** quit Logic, run `killall -9 AudioComponentRegistrar` in Terminal, then reopen it.
  If VoxWarp is still missing: **Logic Pro → Settings → Plug-in Manager**, select **VoxWarp**, click **Reset & Rescan Selection** and make sure **Use** is ticked.
- **"VoxWarp is damaged and can't be opened"** or **"VoxWarp Not Opened"** in a DAW: remove the download flag from the plug-ins, then restart the DAW:
  ```sh
  sudo xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/Components/VoxWarp.component /Library/Audio/Plug-Ins/VST3/VoxWarp.vst3
  ```
- **Ableton Live:** Settings → Plug-Ins → turn on **Use Audio Units v2** and/or **Use VST3 Plug-In System Folders** → **Rescan**.
- **FL Studio:** Options → Manage plugins → **Find installed plugins**.
- **VoxWarp appears twice:** you have an older copy in `~/Library/Audio/Plug-Ins/`. Delete it and keep the one in `/Library/Audio/Plug-Ins/`.

</details>

### 🪟 Windows

1. Download the [**Windows installer**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_Windows_Installer.exe).
2. Run `VoxWarp_Windows_Installer.exe`. If **SmartScreen** appears, click **More info → Run anyway**, then **Yes** in the administrator prompt.
3. Click **Next → Install → Finish**.
4. Rescan plug-ins in your DAW (see below). VoxWarp is in `C:\Program Files\Common Files\VST3\`.

#### If the browser blocks the download

- **Edge** (*"isn't commonly downloaded"*): in the downloads panel, hover the file → **⋯** → **Keep** → **Show more** → **Keep anyway**.
- **Chrome** (*"Suspicious download"* / *"uncommon file"*): click **Keep** (or **Download suspicious file**) in the downloads bubble, or open `chrome://downloads` and choose **Keep**.

#### If Windows blocks the installer

- **"Windows protected your PC"** (SmartScreen): click **More info**, then **Run anyway**.
- **Microsoft Defender removed the file** (new, unsigned files are sometimes flagged by mistake): open **Windows Security → Virus & threat protection → Protection history**, select the VoxWarp item → **Actions → Restore** (or **Allow on device**). Only do this for files downloaded from this page.
- **"Part of this app has been blocked"** (**Smart App Control**, Windows 11): Smart App Control has no per-app exception, so unsigned plug-ins cannot run while it is on.
  The only option is **Windows Security → App & browser control → Smart App Control settings → Off**. Decide carefully: on many Windows versions it cannot be turned back on without reinstalling Windows.

#### No installer? Use the zip

1. Download the [**Windows zip**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_Windows_VST3.zip).
2. Right-click the zip → **Properties** → tick **Unblock** at the bottom → **OK**. This stops Windows from blocking the files inside.
3. Right-click → **Extract All…**
4. Right-click `Install_VoxWarp.bat` → **Run as administrator** (SmartScreen: **More info → Run anyway**).
   Or copy the `VoxWarp.vst3` folder yourself to `C:\Program Files\Common Files\VST3\`.

<details>
<summary><b>Windows: the DAW does not find VoxWarp</b></summary>

- Check that `C:\Program Files\Common Files\VST3\VoxWarp.vst3` exists.
- **FL Studio:** Options → Manage plugins → make sure the VST3 folder is listed → **Find installed plugins** → star VoxWarp.
- **Ableton Live:** Settings → Plug-Ins → **Use VST3 Plug-In System Folders** on → **Rescan**.
- **Reaper:** Options → Preferences → Plug-ins → VST → **Re-scan**.
- **Studio One / Cubase / Bitwig:** open the plug-in manager and rescan.
- VoxWarp is 64-bit only: 32-bit hosts cannot load it.
- Still blocked after a scan? Run this in **PowerShell** (as administrator), then rescan:
  ```powershell
  Get-ChildItem "C:\Program Files\Common Files\VST3\VoxWarp.vst3" -Recurse | Unblock-File
  ```

</details>

### Uninstalling

- **macOS:** in Terminal:
  ```sh
  sudo rm -rf /Library/Audio/Plug-Ins/Components/VoxWarp.component /Library/Audio/Plug-Ins/VST3/VoxWarp.vst3 /Users/Shared/VoxWarp
  sudo pkgutil --forget com.voxwarp.VoxWarp.plugins; sudo pkgutil --forget com.voxwarp.VoxWarp.manual
  ```
- **Windows:** **Settings → Apps → Installed apps → VoxWarp → Uninstall**. If you used the zip, delete `C:\Program Files\Common Files\VST3\VoxWarp.vst3` and `C:\Program Files\VoxWarp`.
- Your user presets stay: `~/Library/Audio/Presets/VoxWarp/` (macOS), `Documents\VoxWarp\Presets\` (Windows).

Works with Logic Pro, GarageBand, FL Studio, Ableton Live, Reaper, Studio One, Cubase, Bitwig and other AU / VST3 hosts.

## Tiếng Việt

<img src="assets/ui_vietnamese_guide.png" alt="Giao diện VoxWarp bằng tiếng Việt với hướng dẫn nhanh" width="100%">

**VoxWarp** tạo hiệu ứng **reverse swell** (reverb ngược "hút vào") và **chop** giọng theo nhịp từ một câu hát. Kết quả được render sẵn, căn đúng ô nhịp, và bạn chỉ cần **kéo thả file WAV 24-bit vào DAW**.

- **Giao diện tiếng Việt:** bấm nút **EN | VI** ở góc trên bên phải của plugin. Tên các nút điều khiển (PITCH, FORMANT…) giữ nguyên tiếng Anh.
- **Hướng dẫn đầy đủ:** [VoxWarp_User_Manual_VI.pdf](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_User_Manual_VI.pdf) (cũng được cài kèm plugin).

### Hướng dẫn cài đặt

> [!IMPORTANT]
> VoxWarp chưa được Apple hay Microsoft ký số, nên lần đầu mở macOS và Windows sẽ cảnh báo.
> Cảnh báo này nghĩa là "file chưa có chữ ký nhà phát triển trả phí", **không phải** đã phát hiện virus.
> Chỉ tải VoxWarp **từ trang này**, rồi làm theo các bước dưới đây.

#### 🍎 macOS (macOS 11 trở lên, Apple Silicon và Intel)

1. Tải [**bộ cài macOS**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_macOS_Installer.pkg).
2. Bấm đúp vào `VoxWarp_macOS_Installer.pkg` trong thư mục **Downloads**.
3. Bấm **Continue → Install** rồi nhập mật khẩu máy Mac.
4. Tắt và mở lại DAW. VoxWarp nằm trong **Audio Units → VoxWarp Audio → VoxWarp** và trong danh sách VST3.

**Nếu macOS chặn bộ cài** (*"Apple could not verify … is free of malware"* hoặc *"… from an unidentified developer"*): bấm **Done** (đừng bấm *Move to Trash*), rồi chọn **một** trong các cách sau:

- **Cách A: System Settings** (mọi phiên bản; là cách bấm duy nhất trên macOS 15 Sequoia trở lên)
  1. Mở **menu Apple → System Settings → Privacy & Security**.
  2. Kéo xuống phần **Security**, sẽ thấy dòng *"'VoxWarp_macOS_Installer.pkg' was blocked…"*.
  3. Bấm **Open Anyway**, nhập mật khẩu, rồi bấm **Open Anyway** thêm lần nữa. Bộ cài sẽ chạy.
  - Nút **Open Anyway** chỉ hiện trong khoảng một giờ sau khi bạn thử mở file. Không thấy nút thì bấm đúp file `.pkg` lại một lần trước.
- **Cách B: chuột phải** (macOS 14 Sonoma trở về trước): giữ **Control** và bấm vào file `.pkg` (hoặc chuột phải) → **Open** → **Open**.
- **Cách C: Terminal** (luôn dùng được): mở **Terminal** (Applications → Utilities), dán dòng dưới, nhấn **Return**, gõ mật khẩu máy Mac (khi gõ sẽ không hiện ký tự nào):
  ```sh
  sudo installer -pkg ~/Downloads/VoxWarp_macOS_Installer.pkg -target /
  ```
  Nếu file của bạn có tên khác (ví dụ `VoxWarp_v1.0.0_macOS_Installer.pkg`): gõ `sudo installer -pkg `, kéo file vào cửa sổ Terminal để dán đường dẫn, rồi gõ thêm ` -target /`.

<details>
<summary><b>macOS: DAW không thấy hoặc không mở được VoxWarp</b></summary>

- **Logic Pro / GarageBand:** tắt Logic, chạy `killall -9 AudioComponentRegistrar` trong Terminal, rồi mở lại.
  Vẫn chưa thấy: **Logic Pro → Settings → Plug-in Manager**, chọn **VoxWarp**, bấm **Reset & Rescan Selection** và đảm bảo ô **Use** được tích.
- DAW báo **"VoxWarp is damaged and can't be opened"** hoặc **"VoxWarp Not Opened"**: gỡ cờ "tải từ Internet" khỏi plugin rồi mở lại DAW:
  ```sh
  sudo xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/Components/VoxWarp.component /Library/Audio/Plug-Ins/VST3/VoxWarp.vst3
  ```
- **Ableton Live:** Settings → Plug-Ins → bật **Use Audio Units v2** và/hoặc **Use VST3 Plug-In System Folders** → **Rescan**.
- **FL Studio:** Options → Manage plugins → **Find installed plugins**.

</details>

#### 🪟 Windows (Windows 10 / 11, 64-bit)

1. Tải [**bộ cài Windows**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_Windows_Installer.exe).
2. Chạy `VoxWarp_Windows_Installer.exe`. Nếu hiện **SmartScreen**, bấm **More info → Run anyway**, rồi bấm **Yes** ở hộp thoại quyền quản trị.
3. Bấm **Next → Install → Finish**.
4. Quét lại plugin trong DAW (xem bên dưới). VoxWarp nằm ở `C:\Program Files\Common Files\VST3\`.

**Nếu trình duyệt chặn tải về:**
- **Edge** (*"isn't commonly downloaded"*): trong bảng Downloads, rê chuột vào file → **⋯** → **Keep** → **Show more** → **Keep anyway**.
- **Chrome** (*"Suspicious download"*): bấm **Keep** (hoặc **Download suspicious file**), hoặc mở `chrome://downloads` và chọn **Keep**.

**Nếu Windows chặn bộ cài:**
- **"Windows protected your PC"** (SmartScreen): bấm **More info**, rồi **Run anyway**.
- **Microsoft Defender xoá mất file** (file mới, chưa ký số đôi khi bị nhận nhầm): mở **Windows Security → Virus & threat protection → Protection history**, chọn mục VoxWarp → **Actions → Restore** (hoặc **Allow on device**). Chỉ làm vậy với file tải từ trang này.
- **"Part of this app has been blocked"** (**Smart App Control**, Windows 11): Smart App Control không cho phép ngoại lệ riêng từng ứng dụng, nên plugin chưa ký số không chạy được khi nó đang bật.
  Cách duy nhất là **Windows Security → App & browser control → Smart App Control settings → Off**. Cân nhắc kỹ: trên nhiều phiên bản Windows, tắt rồi thì không bật lại được nếu không cài lại Windows.

**Không dùng bộ cài? Dùng bản zip:**
1. Tải [**bản zip cho Windows**](https://github.com/vuongnq01102000/VoxWarp-Releases/releases/latest/download/VoxWarp_Windows_VST3.zip).
2. Chuột phải vào file zip → **Properties** → tích **Unblock** ở cuối → **OK**. Bước này giúp Windows không chặn các file bên trong.
3. Chuột phải → **Extract All…**
4. Chuột phải vào `Install_VoxWarp.bat` → **Run as administrator** (SmartScreen: **More info → Run anyway**).
   Hoặc tự chép thư mục `VoxWarp.vst3` vào `C:\Program Files\Common Files\VST3\`.

<details>
<summary><b>Windows: DAW không tìm thấy VoxWarp</b></summary>

- Kiểm tra có `C:\Program Files\Common Files\VST3\VoxWarp.vst3`.
- **FL Studio:** Options → Manage plugins → đảm bảo thư mục VST3 có trong danh sách → **Find installed plugins** → đánh dấu sao VoxWarp.
- **Ableton Live:** Settings → Plug-Ins → bật **Use VST3 Plug-In System Folders** → **Rescan**.
- **Reaper:** Options → Preferences → Plug-ins → VST → **Re-scan**.
- **Studio One / Cubase / Bitwig:** mở trình quản lý plugin và quét lại.
- VoxWarp chỉ có bản 64-bit: DAW 32-bit không mở được.
- Quét rồi vẫn bị chặn? Chạy lệnh này trong **PowerShell** (quyền administrator), rồi quét lại:
  ```powershell
  Get-ChildItem "C:\Program Files\Common Files\VST3\VoxWarp.vst3" -Recurse | Unblock-File
  ```

</details>

#### Gỡ cài đặt

- **macOS:** trong Terminal:
  ```sh
  sudo rm -rf /Library/Audio/Plug-Ins/Components/VoxWarp.component /Library/Audio/Plug-Ins/VST3/VoxWarp.vst3 /Users/Shared/VoxWarp
  sudo pkgutil --forget com.voxwarp.VoxWarp.plugins; sudo pkgutil --forget com.voxwarp.VoxWarp.manual
  ```
- **Windows:** **Settings → Apps → Installed apps → VoxWarp → Uninstall**. Nếu cài bằng zip, xoá `C:\Program Files\Common Files\VST3\VoxWarp.vst3` và `C:\Program Files\VoxWarp`.
- Preset của bạn vẫn được giữ: `~/Library/Audio/Presets/VoxWarp/` (macOS), `Documents\VoxWarp\Presets\` (Windows).


---

<div align="center">
<sub>VoxWarp · AU (macOS) · VST3 (macOS, Windows) · 44.1–96 kHz · 24-bit WAV export</sub>
</div>
