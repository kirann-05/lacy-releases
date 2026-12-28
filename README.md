# Lacy

Your Mac's notch, alive. Lacy is a free notch app for MacBook. It turns the notch into a small pill for music, your calendar, files, timers and quick AI questions.

**Free.** ⬇️ **[Download the latest Lacy (.dmg)](../../releases/latest)** for MacBooks with a notch. Any other Mac: **[get Lacy 1.1](https://getlacy.app/#which-lacy)**.

Free to use, not open source.

Website: **[getlacy.app](https://getlacy.app/)**

## Install
1. Download the latest `Lacy-….dmg` from Releases and drag **Lacy** into **Applications**.
2. Open Lacy. Lacy isn't notarized by Apple yet, so macOS will say **"Lacy" Not Opened**. Click **Done** (not Move to Trash).
3. Go to **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to Lacy, enter your password, and confirm.

You only do this once. After that Lacy keeps itself up to date (menu → **Check for Updates…**).

## Requirements
- macOS 14 Sonoma or later
- Apple silicon or Intel
- Lacy 2 is for MacBooks with a notch, the 2026 MacBook Pro included. Every other Mac gets Lacy 1.1, which draws its own pill under the menu bar.

## Privacy
- No analytics, no account.
- Lacy goes online for:
  - covers: the song's title and artist go to Apple's music catalogue, a Spotify track's ID to Spotify, a video's ID to YouTube
  - lyrics from LRCLIB, if you turn them on
  - the AI icons in Ask, from Google
  - calendars you add by link
  - weather, if you pick a place: where it is, rounded to about 1 km, goes to MET Norway, and Apple looks up a city you type
  - updates, from GitHub
- What you type in Ask goes to the AI you picked.
- Calendar links, clipboard history and settings stay on your Mac.

---
This repository hosts Lacy's downloads and its update feed (`appcast.xml`).
