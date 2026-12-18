<p align="center">
  <img src="assets/icon.png" width="120" alt="Sprite Sheet Studio">
</p>

<h1 align="center">Sprite Sheet Studio</h1>

<p align="center">
  Slice, align, clean, preview, and export your sprites.
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/dudgh7052/SpriteSheetStudio?style=flat-square&label=Version" alt="Version">
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D4?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/License-Freeware-2EA44F?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/Commercial%20Use-Allowed-2EA44F?style=flat-square" alt="Commercial Use">
  <img src="https://img.shields.io/badge/Engine-Independent-808080?style=flat-square" alt="Engine Independent">
</p>

<p align="center">
  <a href="https://github.com/dudgh7052/SpriteSheetStudio/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download">
  </a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#features">Features</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="#license">License</a>
</p>

---

## Overview

**Sprite Sheet Studio** is a standalone desktop application designed to simplify sprite sheet preparation for game development.

From slicing sprite sheets and correcting inconsistent frame positions to removing unwanted pixel artifacts and previewing animations, Sprite Sheet Studio brings essential sprite preparation tools into a single workspace.

Designed for game developers, pixel artists, and anyone working with 2D game assets.

- All-in-one sprite preparation workflow
- No game engine required
- No separate runtime installation required
- Free for both personal and commercial use

<p align="center">
  <img src="assets/screenshots/overview.png" width="100%" alt="Sprite Sheet Studio Workspace">
</p>

---

## Features

### 01. Sprite Sheet Slicing

Split sprite sheets into individual frames and prepare them
for editing, animation, and export.

- Sprite sheet import
- Visual slicing workspace
- Individual frame extraction
- Frame management

<p align="center">
  <img src="assets/screenshots/slicing.png" width="100%" alt="Sprite Sheet Slicing">
</p>

### 02. Smart Alignment

Automatically correct inconsistent sprite positions across
animation frames.

Unlike conventional bounding-box alignment, Smart Alignment
combines Distance Transform-based structural analysis with
OpenCV ECC image registration to improve frame positioning.

This helps reduce unwanted positional shifts caused by
changes in sprite shape, pose, and orientation.

- Automatic horizontal and vertical alignment
- Bottom, Center, and Top alignment presets
- Distance Transform-based structural analysis
- OpenCV ECC-based horizontal position refinement
- Before and After comparison
- Designed for characters, objects, and effects

| Before | After |
| :---: | :---: |
| <img src="assets/previews/alignment-before.gif" width="320"> | <img src="assets/previews/alignment-after.gif" width="320"> |
| Original animation | Smart Alignment applied |

Alignment results may vary depending on the shape and
visual characteristics of the source sprites.

### 03. Image Cleanup

Remove unwanted low-opacity pixel artifacts from imported
images while preserving the original image data.

- Automatic cleanup on import
- Configurable alpha threshold
- Optional isolated pixel component removal
- Original image restoration
- Undo and Redo support

| Original | Cleaned |
| :---: | :---: |
| <img src="assets/screenshots/cleanup-before.png" width="320"> | <img src="assets/screenshots/cleanup-after.png" width="320"> |
| Before cleanup | After cleanup |

### 04. Animation Preview

Preview sprite animations directly within the application
without importing assets into a game engine.

Check frame transitions, alignment consistency, and
animation quality before exporting your assets.

<p align="center">
  <img src="assets/screenshots/animation-preview.png" width="100%" alt="Animation Preview">
</p>

### 05. Sprite Sheet Export

Export processed sprite frames as sprite sheets for use
in game development and other graphics workflows.

Prepare your assets in Sprite Sheet Studio and use them
in your preferred game engine.

<p align="center">
  <img src="assets/screenshots/sheet-export.png" width="100%" alt="Sprite Sheet Export">
</p>

<p align="center">
  <img src="assets/screenshots/sheet-export-result.png" width="600" alt="Sprite Sheet Export Result">
</p>

### 06. Unity Export

Prepare sprite assets for Unity-based game development
using the dedicated Unity export workflow.

<p align="center">
  <img src="assets/screenshots/unity-export.png" width="416" alt="Unity Export">
</p>

<p align="center">
  <img src="assets/screenshots/unity-export-result.png" width="100%" alt="Unity Export Result">
</p>

### 07. Project Management

Save and resume your sprite editing workflow using
the dedicated `.sssproject` project format.

- Project Save and Load
- Recent projects
- Undo and Redo
- Windows project file association with the installed version
- Persistent application settings

### 08. Multilingual Support

Sprite Sheet Studio supports four interface languages.

| Language | Availability |
| :--- | :---: |
| English | Supported |
| 한국어 | Supported |
| 日本語 | Supported |
| 简体中文 | Supported |

### 09. Built-in Update System

Keep Sprite Sheet Studio up to date directly from
the application.

- Automatic update checks
- Manual update checks
- Release notes
- Download progress
- SHA-256 integrity verification
- Installer-based updates

---

## Download

Download the latest version from the official GitHub Releases page.

<p align="center">
  <a href="https://github.com/dudgh7052/SpriteSheetStudio/releases/latest">
    <img src="https://img.shields.io/badge/Download-Sprite%20Sheet%20Studio-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download Sprite Sheet Studio">
  </a>
</p>

| Package | Description |
| :--- | :--- |
| **Setup.exe** | Recommended for most users. Includes installation, shortcuts, and Windows file association. |
| **Portable.zip** | Extract and run without installation. |
| **SHA-256 files** | Verify the integrity of downloaded packages. |

Both the installer and portable versions provide the same core editing features.

---

## Installation

### Installer (Recommended)

1. Download the latest `Setup.exe` from the [Releases](https://github.com/dudgh7052/SpriteSheetStudio/releases/latest) page.
2. Run the installer.
3. Select your preferred language and installation directory.
4. Complete the installation.
5. Launch Sprite Sheet Studio.

### Portable

1. Download the latest `Portable.zip`.
2. Extract the archive to a directory of your choice.
3. Run `SpriteSheetStudio.exe`.

No separate .NET SDK or runtime installation is required.

> [!NOTE]
> Sprite Sheet Studio is currently distributed without a digital signature.
> Windows SmartScreen may display a warning when launching the installer.
>
> Always download the application from the official GitHub Releases page.

---

## Getting Started

A typical sprite preparation workflow:

<p align="center">
  <b>Import → Slice → Cleanup → Align → Preview → Export</b>
</p>

1. Import a sprite sheet or individual sprite images.
2. Slice the sprite sheet into animation frames if necessary.
3. Remove unwanted pixel artifacts.
4. Apply Smart Alignment to improve frame consistency.
5. Preview the animation.
6. Export the processed sprites or save your project.

Individual features can also be used independently according to your workflow.

---

## System Requirements

| Component | Requirement |
| :--- | :--- |
| Operating System | Windows |
| Architecture | x64 |
| Game Engine | Not required |
| .NET Runtime | Included |
| Internet Connection | Required for downloading and checking updates |

Core editing features can be used offline.

---

## Built With

<p>
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/Avalonia%20UI-8B44AC?style=flat-square" alt="Avalonia UI">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/NSIS-555555?style=flat-square" alt="NSIS">
</p>

| Technology | Purpose |
| :--- | :--- |
| C# / .NET | Application development |
| Avalonia UI | Desktop user interface |
| OpenCV / OpenCvSharp | Image analysis and registration |
| NSIS | Windows installer |
| GitHub Releases | Software distribution and updates |

---

## License

Copyright © 2026 dudgh7052. All rights reserved in the proprietary portions of Sprite Sheet Studio.

Sprite Sheet Studio is proprietary freeware provided free of charge for both personal and commercial use.

### Permitted

- Personal and educational use
- Professional and commercial use
- Individual and team-based game development
- Commercial use of assets processed or exported using the software, subject to the rights of the original assets

### Restrictions

The product license does not grant permission to:

- Sell or resell the software itself
- Redistribute the proprietary application
- Modify or distribute modified versions of the proprietary application
- Claim ownership of the software

Rights granted by applicable law are unaffected.

The application source code is not publicly distributed.

Third-party components remain subject to their respective licenses. Nothing in the product license restricts rights granted by those licenses.

See the product license and third-party notices included in the distribution packages for details.

---

<p align="center">
  <strong>Sprite Sheet Studio</strong>
  <br>
  A dedicated sprite preparation tool for game development.
</p>

<p align="center">
  Developed by <a href="https://github.com/dudgh7052">dudgh7052</a>
  <br>
  Copyright © 2026 dudgh7052.
</p>