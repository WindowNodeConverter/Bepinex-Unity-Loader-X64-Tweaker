# Bepinex‑Unity‑Loader‑X64‑Tweaker

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0284c7?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-65a30d?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0d9488?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-e11d48?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

**Author:** WindowNodeConverter

**Domain:** Game‑modding‑tools

---

## Overview

Bepinex‑Unity‑Loader‑X64‑Tweaker is an open‑source helper designed for 64‑bit Unity titles that rely on the BepInEx framework. It streamlines the process of injecting and adjusting BepInEx components, making it easier for developers and hobbyists to create, test, and iterate on mods.

---

## Key Features

- **Full 64‑bit support** – Works with modern Unity builds compiled for x64.
- **Seamless BepInEx integration** – Automates the placement and configuration of BepInEx files.
- **Runtime tweaking** – Adjusts loader settings on the fly without rebuilding the game.
- **Cross‑platform scripts** – Simple batch / shell scripts for Windows and Linux.
- **Open‑source & extensible** – Licensed under MIT, ready for community contributions.

---

## Getting Started

1. **Download** the latest release from the setup page.
2. Extract the archive into your Unity game's root folder.
3. Run the provided `setup.bat` (Windows) or `setup.sh` (Linux) to install BepInEx and apply the tweaks.
4. Launch the game – the loader will activate automatically.

## Usage Tips

- Keep your BepInEx version up to date; the tweaker works best with the latest stable release.
- Test new plugins in a clean copy of the game folder to avoid unwanted side effects.
- Use the `--debug` flag in `run_loader.exe` to view detailed output when troubleshooting.

---

## Contributing

Contributions are welcome! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Submit a pull request with a clear description of changes.

Read the [CONTRIBUTING.md](CONTRIBUTING.md) file for detailed guidelines.

---

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## Download / Get Started

<div style="text-align:center; margin-top:20px;">
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank" style="display:inline-block; background:#28a745; color:#fff; padding:12px 24px; border-radius:6px; text-decoration:none; font-weight:bold;">Download & Setup</a>
</div>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```