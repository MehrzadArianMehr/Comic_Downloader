<a href="https://github.com/MehrzadArianMehr/Comic_Downloader/releases/latest"><img src="docs/readme/hero.png" width="100%" alt="BatCave. Paste a link. Pick chapters. Read."></a>

<p align="center">
  <a href="https://github.com/MehrzadArianMehr/Comic_Downloader/releases/latest">Download ›</a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="#download">How to start ›</a>
  <br>
  <sub>macOS · Windows 10 and 11 · Linux</sub>
</p>

<p align="center">
  <img src="docs/readme/stat-1.png" width="49%" alt="">
  <img src="docs/readme/stat-2.png" width="49%" alt="">
</p>

<br>

BatCave downloads comics from batcave.biz. Paste a comic's link, choose the chapters and get CBZ and PDF files, ready for any comic reader or Apple Books.

## What it does

- **Shows the comic.** Paste a link and BatCave shows the cover, the year, the publisher, the writer and the artist, with every chapter in a grid.
- **Downloads what you pick.** Choose one chapter, a few or all of them. Each cell in the grid fills as its pages arrive.
- **Is quick and sure.** Eight pages download at once, and a page that fails is tried again up to three times. Pages already on disk are skipped, so a stopped download goes on where it stopped.
- **Makes CBZ and PDF.** Choose either or both. The files are saved in `~/Downloads/BatCave Comics`, in a `cbz` and a `pdf` folder, and listed in the app's library.
- **Sends to Apple Books.** On a Mac, new PDFs can go straight to Apple Books. With iCloud Drive on for Books, they appear on your iPhone and iPad too.
- **Keeps an eye on the battery.** The window shows your battery level, for long downloads on a laptop.

## Download

Get the latest version from [Releases](https://github.com/MehrzadArianMehr/Comic_Downloader/releases/latest):

| System | File |
|---|---|
| macOS with Apple Silicon | `BatCave-macOS-AppleSilicon.dmg` |
| macOS with Intel | `BatCave-macOS-Intel.dmg` |
| Windows 10 and 11 | `BatCave-Windows-x64.exe` |
| Linux | `BatCave-Linux-x64` |

### First launch

- **macOS:** open the DMG and drag BatCave to Applications. The first time, right-click it and choose **Open**.
- **Windows:** if SmartScreen appears, choose **More info › Run anyway**. BatCave uses Microsoft Edge or Chrome for its window.
- **Linux:** run `chmod +x BatCave-Linux-x64 && ./BatCave-Linux-x64`. You need Chrome or Chromium.

## Use

1. Copy the link of a comic's page on batcave.biz and paste it into BatCave.
2. Choose the chapters, and CBZ, PDF or both.
3. Choose **DOWNLOAD**.

If the site asks you to confirm in a browser first, BatCave opens a window where you can do it, then carries on.

To use Apple Books, choose **books** in the window and turn on **Auto-send every downloaded PDF**. To get the books on an iPhone or iPad, turn on **Books › Settings › General › iCloud Drive** there.

## Your data

BatCave has no account and no server of its own. It connects only to batcave.biz. Its settings and the site's cookies stay on your computer, in `~/.batcave_settings.json` and `~/.batcave_cookies.txt`.

Please download only what you are allowed to, and support the creators of the comics you read.

## License

© 2026 Mehrzad ArianMehr. All rights reserved.

BatCave is closed-source software, released as compiled apps only. You can download and use it for personal use. Copying, changing, reverse-engineering or redistributing it without permission is not allowed. See [LICENSE](LICENSE).
