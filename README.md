<h2 align="center">HDRDisplayCalibrate — mod by DMD61</h2>

<h3 align="center">SDR and HDR display calibration for Windows with an ordinary colorimeter</h3>

<p align="center">
A modified version of <a href="https://github.com/AndriyOrlov/HDRDisplayCalibrate">HDRDisplayCalibrate</a> by Andrii Orlov (DeadSue).
It measures the screen and writes a native Windows <b>MHC2 profile</b> for HDR and an <b>ICC profile</b> for SDR,
with guided steps for the probe, ArgyllCMS bundled and an Italian translation.
</p>

<p align="center">
  <a href="https://github.com/Victory61/HDRDisplayCalibrate/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows%2011-0078D4?style=for-the-badge&logo=windows11&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://github.com/Victory61/HDRDisplayCalibrate/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Victory61/HDRDisplayCalibrate?include_prereleases&label=release"></a>
  <a href="https://github.com/Victory61/HDRDisplayCalibrate/actions/workflows/build.yml"><img alt="Build" src="https://github.com/Victory61/HDRDisplayCalibrate/actions/workflows/build.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue"></a>
  <img alt=".NET 10 WPF Fluent" src="https://img.shields.io/badge/.NET%2010-WPF%20Fluent-512BD4">
</p>

<h4 align="center">
  <a href="#-what-this-mod-adds">What this mod adds</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-install">Install</a> ·
  <a href="#-hdr-in-windows-what-to-know">HDR notes</a> ·
  <a href="#-build">Build</a> ·
  <a href="#-license-and-credit">License</a> ·
  <a href="#-in-italiano">Italiano</a>
</h4>

> [!NOTE]
> This is an independent mod, not the official release. Problems with this version should be reported here,
> not to the original author. All changes are listed in [NOTICE](NOTICE).

## 🧩 What this mod adds

**Guided steps and setup**
* Guided dialogs for the probe: where to place it (front/side diagram), reminders between steps, when to remove it.
  Cancelling any dialog stops before a measurement starts.
* ArgyllCMS is bundled and always used first, so an old setting cannot point to another ArgyllCMS version.
* Firewall rules for the ArgyllCMS tools are created once, so Windows no longer asks during a measurement.
* The app opens on HDR or SDR calibration depending on the monitor and switches Windows HDR on or off by itself.

**HDR calibration**
* "Before you start" check (monitor brightness read through DDC/CI); step 1 does not start unless
  "SDR content brightness" is at 100.
* Smoothed grey curves in the HDR pipeline: no more banding from probe noise in the MHC2 LUT.
* 24-colour ΔE2000 check in the final verification; report saved automatically as PDF or HTML.
* Test patterns page to check the result by eye, each pattern with what a correct result and a defect look like.
* On closing: SDR content brightness goes back to its previous value, test profiles and work files are removed.

**SDR calibration**
* Three modes only — Standard, Advanced, Maximum (119 / 211 / 461 patches) — with the estimated time.
* Optional room-light measurement in its own step, before the calibration.
* Guided brightness check before the measurement, with the live white level and the target.
* Status line on the patch window (stage, pass, patch N of M).
* Profile named with monitor model, date and time; the report is saved automatically; the work folder is
  removed at the end (you are asked first).

**16 interface languages**: English, Ukrainian, Italian, Chinese, Hindi, Spanish, Arabic, French, Bengali, Portuguese,
German, Indonesian, Japanese, Korean, Russian and Polish. Italian, Japanese, Korean, Russian and Polish are added by
this mod, and its new strings are translated into every language (AI translations: corrections are welcome).

Tested on an LG UltraGear (HDR) with a Calibrite Display Pro: HDR 24-colour check ΔE2000 average 0.96, max 2.06.

## ✨ Features

All the features of the original app are kept:

| | |
|---|---|
| 🌈 **HDR calibration (MHC2)** | 5-step wizard: measure the panel → find the real peak → PQ curve with a soft roll-off → per-channel grey balance → compensation for the SDR curve Windows also applies in HDR. Produces a Windows-native MHC2 profile. |
| 🖥️ **SDR calibration** | ArgyllCMS dispcal + colprof: white point, luminance, gamma 2.2 / 2.4 / BT.1886 / sRGB / L\*, optional room-light adaptation. Installs the profile and loads the video LUT. |
| 📈 **Live meter** | Continuous readings while you adjust the monitor menu: cd/m², CCT, xy, ΔE to target and R/G/B hints. |
| 🎛️ **Auto OSD (DDC/CI)** | Sets the monitor's own RGB gains and brightness toward the target. |
| ✅ **Verify & report** | White, black, contrast, gamma tracking, ΔE2000 of greys and colours, tables and charts. |
| 🔺 **Gamut** | Coverage vs sRGB, Adobe RGB, DCI-P3 and Rec.2020, 2D and 3D. |
| 🧊 **3D LUT** | Export for madVR (.3dlut), DaVinci Resolve / OBS (.cube), eeColor and ReShade (.png). |
| 🛡️ **Safe by design** | Esc cancels any measurement at once and restores the calibration. |

## 📸 Screenshots

Screenshots of the mod (interface shown in English):

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/04_hdr_calibration.png" alt="HDR calibration wizard"></td>
    <td width="50%" valign="top"><img src="docs/screenshots/03a_sdr_calibration.png" alt="SDR calibration"></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/02_live_meter.png" alt="Live meter"></td>
    <td width="50%" valign="top"><img src="docs/screenshots/08_gamut.png" alt="Gamut coverage"></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/09_3d_lut.png" alt="3D LUT export"></td>
    <td width="50%" valign="top"><img src="docs/screenshots/06_verify_and_report.png" alt="Verify and report"></td>
  </tr>
</table>

## 📦 Install

1. Download the installer `HDRDisplayCalibrate.<version>.exe` from [Releases](../../releases/latest) and run it.
   ArgyllCMS is included: nothing else to install.
2. The installer is not code-signed, so Windows SmartScreen may show a warning: click **More info → Run anyway**.
   You can check the file against the SHA-256 published with each release.
3. Plug in a colorimeter supported by ArgyllCMS (Calibrite / X-Rite i1Display Pro, ColorMunki Display, Spyder…).

Requires Windows 11 x64; HDR calibration needs an HDR display.

## 🌈 HDR in Windows: what to know

* An HDR (MHC2) profile takes effect only after you select it in **Settings → Display → Color management** while
  HDR is on. The wizard installs it and opens that page.
* The same goes for SDR: confirm the new SDR profile on that page too.
* Keep **Auto colour management (ACM)** off in SDR, otherwise Windows uses the HDR profile in SDR as well.
* Calibrate with "SDR content brightness" at 100 % and the monitor's HDR brightness at maximum.

## 🛠 Build

Built with GitHub Actions (`.github/workflows/build.yml`). Locally:

```bash
dotnet publish src/HDRDisplayCalibrate.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

## 📄 License and credit

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).

**Based on HDRDisplayCalibrate by Andrii Orlov (DeadSue)** — original project:
[github.com/AndriyOrlov/HDRDisplayCalibrate](https://github.com/AndriyOrlov/HDRDisplayCalibrate).
Modifications by DMD61, made with the help of Claude (AI). This mod is not endorsed by the original author.

ArgyllCMS (AGPL-3.0, by Graeme W. Gill) is included as unmodified command-line tools; its source code is available at
[argyllcms.com](https://www.argyllcms.com/).

---

## 🇮🇹 In italiano

**Calibrazione di monitor SDR e HDR in Windows con un normale colorimetro.** Versione modificata da DMD61 di
[HDRDisplayCalibrate](https://github.com/AndriyOrlov/HDRDisplayCalibrate) di Andrii Orlov (DeadSue). Il programma
misura lo schermo e crea un profilo **MHC2** nativo di Windows per l'HDR e un profilo **ICC** per l'SDR.

**Cosa aggiunge questa versione**

* Finestre guidate per la sonda: dove posizionarla, promemoria tra i passaggi, quando toglierla.
* ArgyllCMS incluso nell'installazione; regole del firewall create una sola volta.
* **HDR:** controllo iniziale della luminosità, curve dei grigi levigate (niente banding), controllo a 24 colori
  (ΔE2000), report salvato in automatico, pagina dei pattern di prova, ripristino della luminosità SDR alla chiusura.
* **SDR:** tre modalità (Standard, Avanzata, Massima: 119 / 211 / 461 patch) con il tempo stimato, misurazione
  facoltativa della luce ambientale, controllo guidato della luminosità, avanzamento sulla finestra delle patch,
  profilo con nome del monitor, data e ora, report salvato in automatico.
* Interfaccia in 16 lingue: aggiunti italiano, giapponese, coreano, russo e polacco, e le frasi nuove di questa versione
  sono tradotte in tutte le lingue (traduzioni fatte con l'IA: le correzioni sono benvenute).

**Installazione:** scarica l'installer da [Releases](../../releases/latest) ed eseguilo; ArgyllCMS è già incluso.
L'installer non è firmato: se Windows mostra un avviso, clicca **Ulteriori informazioni → Esegui comunque**.
Serve Windows 11 e un colorimetro supportato da ArgyllCMS.

Licenza Apache 2.0. Basato su **HDRDisplayCalibrate di Andrii Orlov (DeadSue)**; modifiche di DMD61 realizzate con
l'aiuto di Claude (IA). Questa versione non è approvata dall'autore originale.
