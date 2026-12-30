# Dota2Guide

**A desktop reference for Dota 2 heroes and abilities.**

Dota2Guide is a Windows application designed to make Dota 2 hero information easier to explore. The project is intended for players who want a convenient desktop reference while learning about heroes and their abilities.

> This repository contains the Windows installer. The installer has not been executed as part of this documentation review.

## Features

- Explore Dota 2 hero information.
- Browse hero and ability reference material.
- Access a dedicated desktop guide without navigating multiple browser pages.
- Learn more about the game's diverse hero roster.

The installer contains references to Dota 2 hero portraits and ability images. An internet connection may be required to retrieve external assets.

## Installation

1. Download `Dota2Guide-Setup-4.1.3.1087.exe` from this repository or its Releases page.
2. Verify the installer checksum before opening it.
3. Double-click the installer and follow the on-screen instructions.
4. Launch Dota2Guide after installation.

### System requirements

| Requirement | Details |
| --- | --- |
| Platform | Windows |
| Architecture | 32-bit installer; compatibility depends on your Windows environment |
| Internet | Recommended for externally hosted assets |
| Disk space | Allow sufficient space for installation and application data |

## Installer details

| Property | Value |
| --- | --- |
| Installer | `Dota2Guide-Setup-4.1.3.1087.exe` |
| Version (filename) | 4.1.3.1087 |
| File size | 75,742,575 bytes |
| Installer technology | NSIS |
| SHA-256 | `63190be061592d5762d585e6609b0d54e8ad5c5c3821aa7dbfde1b5b67924972` |

To verify the installer in PowerShell:

```powershell
Get-FileHash .\Dota2Guide-Setup-4.1.3.1087.exe -Algorithm SHA256
```

## Project status

This repository distributes a compiled Windows installer. The source code, supported Windows versions, full feature list, and data-update schedule have not been independently verified.

## Issues and feedback

If you encounter a problem, please open a GitHub issue and include:

- Your Windows version.
- The application version.
- Steps to reproduce the issue.
- Screenshots or error messages, if available.

## Disclaimer

Dota2Guide is an independent community project and is not affiliated with or endorsed by Valve Corporation. Dota 2, its hero names, and associated artwork belong to their respective owners.

