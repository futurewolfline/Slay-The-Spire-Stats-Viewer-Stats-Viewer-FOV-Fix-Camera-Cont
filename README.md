# Slay-The-Spire-Stats-Viewer-Stats-Viewer-FOV-Fix-Camera-Cont

**Author:** futurewolfline

**Category:** Games – Trainers & Mods

---

## Overview

A community‑driven tool that lets you view detailed run statistics from *Slay the Spire* and apply optional field‑of‑view (FOV) and camera adjustments. It is open‑source, lightweight, and designed to integrate smoothly with the vanilla game experience.

---

## Features

- **Run statistics viewer** – inspect damage, gold, relics, cards, and more from any completed run.
- **FOV tweak** – broaden or narrow the visible area to suit your display setup.
- **Camera controls** – fine‑tune camera speed and zoom for smoother navigation.
- **In‑game overlay** – optional on‑screen display that can be toggled on or off.
- **Configurable shortcuts** – assign hotkeys for quick access to stats or camera actions.
- **Cross‑platform** – works on Windows, macOS, and Linux (via Java).
- **Fully open source** – contributions welcome via pull requests.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive into the root folder of your *Slay the Spire* installation.
3. Run `SlayTheSpireStatsViewer.jar`. The first launch will generate a `config.json` file that you can edit to enable/disable FOV or camera tweaks.

---

### Launching the viewer

- Double‑click the JAR file or start it from a terminal:

  ```bash
 java -jar SlayTheSpireStatsViewer.jar
  ```

- The main window lists all recorded runs. Click a run to see detailed statistics.

### Enabling FOV / Camera tweaks

Edit `config.json` (created on first run) and set the desired values:

```json
{
 "enableFOV": true,
 "fovAngle": 75,
 "cameraSpeed": 1.2,
 "cameraZoom": 1.0,
 "hotkeys": {
    "toggleOverlay": "F9",
    "nextRun": "Right",
    "prevRun": "Left"
 }
}
```

- `enableFOV` – turn the field‑of‑view adjustment on or off.
- `fovAngle` – angle in degrees (default 70).
- `cameraSpeed` – multiplier for camera movement.
- `cameraZoom` – default zoom level.

Save the file and restart the program for changes to take effect.

### In‑game overlay

Press the hotkey defined as `toggleOverlay` (default **F9**) to show or hide the stats overlay while playing.

---

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes.

Please follow the existing code style and include tests for new functionality.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.

Happy climbing!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```