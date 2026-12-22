# Psud Game Update Package

The updater-ready source includes menu.py, assets/, and play_games/bedroom, visit, and ferris.
The release folder contains the versioned update payload. The supplied Psud icon is in assets/psud_icon.ico.

## Install and run

Install Python 3, then create an isolated environment and install the launcher's
Pygame dependency:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pygame
python menu.py
```

The launcher opens a window where you can start the included games.

## Build the launcher

Install PyInstaller in the activated environment and build using the repository's
spec file:

```sh
python -m pip install pyinstaller
pyinstaller psud_game_launcher_with_icon.spec
```

The build output is written under `dist/`.
