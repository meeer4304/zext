<p align="center">
  <img src="website/assets/zext-mark.png" width="104" alt="Zext icon">
</p>

<h1 align="center">Zext</h1>

<p align="center">A simple, offline Windows archive tool by Wadera.</p>

<p align="center">
  <a href="https://github.com/meeer4304/zext/releases/download/v1.2/Zext-Setup-1.2.exe"><strong>Download Zext 1.2 for Windows</strong></a>
</p>

Zext creates ZIP archives and extracts ZIP and RAR files. Its compact Explorer actions keep everyday archive work close to your files.

## Features

- Create ZIP files with store, balanced, or smallest-size compression.
- Extract ZIP and RAR archives.
- Use compact progress and completion windows from File Explorer.
- Add one or several selected files to a ZIP beside the selection.
- Choose **Extract to...** to select an extraction folder.
- Optionally use Zext mode, which removes the source archive after a successful extraction.
- Run locally; archive processing does not require an online account.

## Install

1. Download and run [Zext-Setup-1.2.exe](https://github.com/meeer4304/zext/releases/download/v1.2/Zext-Setup-1.2.exe).
2. Choose whether to add Zext to **Open with** and whether to install the nested File Explorer actions.
3. Finish setup and launch Zext from the Start menu.

The Explorer integration is optional. If you skip it during setup, run the installer again and enable **Add nested Zext actions to file, archive, and folder menus**.

## Use from File Explorer

Right-click files, folders, or ZIP/RAR archives and open the **Zext** submenu:

- **Add to archive...** creates a ZIP beside the selected item(s), choosing a numbered filename if needed.
- **Compress to ZIP** creates a ZIP with the selected compression preset.
- **Extract here** extracts beside the archive.
- **Extract to...** prompts for the destination folder.
- **Open in Zext...** opens an archive in the full app.

For multiple selected files, choose **Add to archive...** once to create one ZIP containing the selection.

> **Zext mode note:** the Zext-mode **Extract here** action removes the original archive after a successful extraction. Choose the keep-archive action when you want to retain it.

## Troubleshooting

- **The Zext submenu is missing:** rerun the installer and enable the Explorer integration option. Windows may need a moment to refresh its context menu.
- **The archive is not created beside the selection:** reinstall Zext 1.2 so Explorer receives the selected file paths, then try again.
- **A ZIP already exists with that name:** Zext preserves it and creates a numbered ZIP instead.

## System requirements

- Windows 10 or later, 64-bit.
- No separate .NET installation is required; the installer includes the app runtime.

## Project

Publisher: **Wadera**  
Repository: [github.com/meeer4304/zext](https://github.com/meeer4304/zext)
