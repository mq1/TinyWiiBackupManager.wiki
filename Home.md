### 💾 Drive formatting
- https://gbatemp.net/threads/usb-loader-gx-troubleshooting-guide.617564/#fs

### ❗ Troubleshooting
- <kbd>i/o error</kbd> → TWBM can be run as administrator to avoid permission issues
- <kbd>GameCube games converted with TWBM < v4.3.2 don't boot</kbd> → run the path normalization tool once
- <kbd>Can't run as root on linux (no dialogs)</kbd> → install the zenity package with your package manager

### ❣️ Useful resources
- https://wii.hacks.guide/wii-loaders
- https://wii.hacks.guide/wii-backups

### 🦀 Don't like GUIs?
- [nodtool](https://github.com/encounter/nod) is great for power users

### 🔧 Libraries/projects used
- [GameTDB](https://www.gametdb.com/)
- [nod](https://github.com/encounter/nod)
- Microsoft Copilot for the logo

### 🧑‍💻 Advanced
- The environment variable `TWBM_DISABLE_UPDATES` can be set to disable update checking (useful for packaging)
- You can launch twbm directly with `./twbm-path <mount_point>` to open directly the base drive/directory
- Are you a wii homebrew app developer? Claim an avatar! https://github.com/mq1/TinyWiiBackupManager/blob/main/src/ui/developers.rs
