# HiFi Add-on Weapon Fixer GTA V

**Advanced GTA V & FiveM Weapon Resource Utility**  
Developed by **HiFi GAMING STAR**

HiFi Add-on Weapon Fixer GTA V is a Windows desktop application designed to inspect, repair, process, and prepare custom weapon resources for FiveM servers and GTA V Story Mode DLC workflows.

The application provides two dedicated processing modes in one interface, helping users handle weapon metadata, resource configuration, generated snippets, and output packaging through a guided workflow.

## Features

### FiveM Server Mode
- Inspect custom weapon resource folders.
- Detect weapon metadata and related files.
- Review weapon identifiers, display names, hashes, groups, and wheel slots.
- Automatically repair supported `HumanNameHash` metadata.
- Validate and normalize supported metadata XML files.
- Upgrade legacy `__resource.lua` manifests to `fxmanifest.lua`.
- Generate weapon-related test commands.
- Generate weapon name registration scripts.
- Generate `ox_inventory` configuration snippets.
- Generate `qb-core` configuration snippets.
- Export processed resource files to a selected output directory.

### GTA V Story Mode (DLC)
- Prepare custom weapon resources for a Story Mode DLC structure.
- Generate `content.xml` and `setup2.xml`.
- Generate a `dlclist.xml` entry for the created DLC pack.
- Build an OPEN RPF7 archive when the relevant option is enabled.
- Optionally generate GXT2 display-name data.
- Export an unpacked DLC source folder when enabled.
- Generate a Story Mode installation guide.
- Generate a Menyoo weapon reference guide.

### General Application Features
- Separate FiveM and Story Mode workflows.
- Weapon inspection and metadata overview.
- Editable custom weapon display names.
- Drag-and-drop folder workflow.
- Selectable input and output directories.
- Processing progress and status reporting.
- Detailed processing logs.
- Copy generated commands and configuration snippets.
- Export logs for troubleshooting.

## Installation

1. Open the official GitHub Releases page:  
   `https://github.com/MalikNomi67/HiFi-Add-on-Weapon-Fixer-GTAV/releases`
2. Download the latest Windows installer.
3. Run the downloaded setup file.
4. Follow the installation wizard.
5. Launch HiFi Add-on Weapon Fixer GTA V from the installed application shortcut.

Replace `[GITHUB_USERNAME]` with the actual GitHub username before publishing.

The exact supported Windows version, .NET runtime requirements, installer filename, and installation options must be confirmed against the final compiled release.

## Basic Usage

1. Launch HiFi Add-on Weapon Fixer GTA V.
2. Select the target workflow: FiveM Server Mode or GTA V Story Mode (DLC).
3. Select or drag and drop the input weapon resource folder.
4. Choose an output directory.
5. Review the detected weapon information.
6. Adjust supported processing options and custom display names.
7. Start processing.
8. Review the generated output, warnings, and processing logs.

Always keep a backup of your original weapon resource before processing it.

## FiveM Output

Depending on the selected options and detected files, the application may generate or update resource files and provide weapon name registration scripts, weapon command scripts, `ox_inventory` snippets, `qb-core` snippets, updated resource manifest files, and processed metadata files.

Review generated snippets and adapt them to your server's existing framework and resource structure before using them.

## Story Mode Output

Depending on the selected options, the application may generate a DLC pack directory structure, `content.xml`, `setup2.xml`, `dlclist_entry.txt`, `INSTALL_STORY_MODE.txt`, an optional RPF7 archive, optional GXT2 display-name data, and optional unpacked DLC source files.

Follow the generated installation guide and back up relevant game files before making changes.

## Important Technical Notes

- RPF7 archive generation has format-specific limitations.
- The current RPF7 builder uses OPEN encryption.
- Detected RSC7 resources have a 16 MB single-entry limit in the current builder.
- Stream assets without an RSC7 header may not load correctly in GTA V Legacy.
- Generated output depends on the structure and validity of the supplied input resource.
- Compatibility with individual game versions, mods, frameworks, and third-party tools is not guaranteed.

## Requirements

This is a Windows desktop application. Exact supported Windows versions and runtime requirements must be confirmed against the final compiled release. Check the release notes for verified requirements.

## Releases and Downloads

Download the latest installer from:  
`https://github.com/MalikNomi67/HiFi-Add-on-Weapon-Fixer-GTAV/releases`

For safety, download release files only from the official repository.

## Support and Bug Reports

1. Check the documentation.
2. Review the generated processing logs.
3. Check the existing GitHub Issues.
4. Open a bug report with the application version, steps to reproduce the issue, and relevant logs.

Do not upload private server data, personal information, or proprietary files in public issues.

## Disclaimer

HiFi Add-on Weapon Fixer GTA V is an independent community utility. It is not affiliated with, endorsed by, sponsored by, or officially connected to Rockstar Games, Take-Two Interactive, Cfx.re, FiveM, or their respective partners.

Grand Theft Auto, GTA V, FiveM, and other referenced names and trademarks belong to their respective owners.

Users are responsible for ensuring that their use of this software and generated files complies with applicable game terms, platform rules, and third-party licenses.

## License

This repository is distributed under the terms described in [LICENSE](LICENSE).

Unless explicitly stated otherwise, all rights are reserved. Public access to this repository does not automatically grant permission to redistribute, modify, or commercially use the software.

---

**Developed by HiFi GAMING STAR**  
https://www.youtube.com/@hifigamingstar?sub_confirmation=1
