##
<img width="889" height="505" alt="vokoscreenNG-2027-01-02_09-04-18 511" src="https://github.com/user-attachments/assets/68cdfc88-abd6-4edf-a43d-0b6f5b496978" />



# Lupita

**Very fast file finder for Linux.** Pick a folder or a drive, press Scan, and filter as you type.

## 1. HOW IT WORKS
   - Lupita scans a selected folder (or drive) recursively in a background thread, keeping the interface responsive while thousands of entries are indexed in memory.
   - Virtual system folders (/proc, /sys, /dev, /run, /snap) are skipped automatically, and symbolic link loops are avoided by tracking each real folder (device/inode) once.
    
## 2. MAIN FEATURES
   - Ultra-fast scanning and incremental real-time filtering (All / Folders only / Files only).
   - Several words in any order: at least one in the name, the rest in the name or folder.
   - The letters found are shown in bold and underlined.
   - A word starting with - is excluded (for example: invoice -2024).
   - Accents are ignored when searching and when sorting by name.
   - Sorting by Name, Extension, Folder, Date, or Size (click any column header).
   - Multi-selection with Ctrl+Click and Shift+Click; status bar shows count and total size.
   - Double-click an item to open it, or Shift+Double-click to open its containing folder.
   - Right-click context menu: Open file, Open folder, Copy full path, Export selected to CSV.
   - Keys: Enter in the path box scans, Esc clears the filter, Enter opens the item, Shift+Enter its folder.
   - Single instance per user (running as root does not block a normal user).
   - Remembers window size, maximized state, and column widths between sessions.
   - Minimize to system tray on close (optional).
   - Language: choose it in Menu -> Setup and restart Lupita.
      
## Requirements
Linux with GTK2. Developed on Linux Mint. Some distributions do not install GTK2 by default
(missing `libgdk-x11-2.0`); install your distribution's GTK2 package.

## Run
```
chmod +x Lupita
./Lupita
```

## Support
Lupita is free. If you find it useful: https://paypal.me/jrafaelcastro

Made by Rafa (Malaga, Spain) with Lazarus/FPC, with help from Claude.



