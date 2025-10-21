### 💾 Drive formatting
🌐 https://gbatemp.net/threads/usb-loader-gx-troubleshooting-guide.617564/#drive \
📚 **TLDR:** MBR Drive, FAT32 Partition, 32KB cluster size (or 64KB if the drive is >64GB)

### ❗ Troubleshooting
- `i/o error`: TWBM can be run as administrator to avoid permission issues

### ❣️ Useful resources
- https://wii.hacks.guide/wii-loaders
- https://wii.hacks.guide/wii-backups
- https://wii.hacks.guide/faq#storage-device-faq

### Don't like GUIs?
🦀 [nodtool](https://github.com/encounter/nod) is great for power users

### Libraries/projects used
❤️ [GameTDB](https://www.gametdb.com/)\
🦀 [nod](https://github.com/encounter/nod) \
🤖 Microsoft Copilot for the logo

### Advanced
- The environment variable `TWBM_DISABLE_UPDATES` can be set to disable update checking (useful for packaging)
- You can launch twbm directly with `./twbm-path <mount_point>` to open directly the base drive/directory
- Are you a wii homebrew app developer? Claim an avatar! https://github.com/mq1/TinyWiiBackupManager/blob/main/src/ui/developers.rs
