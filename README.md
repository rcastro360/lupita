# Lupita 1.29

**Very fast file finder for Linux.** Pick a folder or a drive, press Scan, and filter as you type.

## Features
- Fast scanning in the background, with real-time filtering
- Search several words in any order, with the matches highlighted
- Exclude words with a minus sign (`invoice -2024`); accents are ignored
- Show all, folders only or files only
- Sort by name, extension, folder, date or size
- Open a file or its folder, copy the path, export the selection to CSV
- Optionally save the last scan and load it on startup
- Optional minimize to tray
- Translate it into any language (Menu, Setup, Translate Lupita); translations are saved in the lang folder
- Keyboard: Enter to scan or open, Shift+Enter to open the folder, Esc to clear the filter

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
