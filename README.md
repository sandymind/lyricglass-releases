# LyricGlass

Synced, romanized song lyrics on a Windows 10 acrylic glass overlay. It follows the song playing in Spotify, YouTube (in any browser), YouTube Music, Apple Music, Winamp and other players. Written in Rust: a single ~2.8 MB exe with no runtime, about 40 MB of RAM and near-zero CPU while idle.

Made by **Sandy Mind** · [sandymind.my.id](http://sandymind.my.id/) · Support development on [Saweria](https://saweria.co/sandymind) ☕ or via QRIS (**⋯ → Dukung via QRIS** in the app) · Built with [Claude Code](https://claude.com/claude-code)

![LyricGlass](docs/screenshot.png)

## Install
1. Download `LyricGlass.exe` from the [latest release](https://github.com/sandymind/lyricglass-releases/releases/latest).
2. Put it in a folder you'll keep (for example `Documents\LyricGlass`) and double-click it. No installation and no admin rights needed.
   - If **"Windows protected your PC"** (SmartScreen) appears: click **More info → Run anyway** (the EXE isn't digitally signed yet).
3. Play a song. The lyrics appear on the glass panel.
4. Optional: **⋯ → Jalankan saat Windows mulai** starts it with Windows (hidden in the tray until music plays).

Requires Windows 10 or 11.

## Features
- **Finds lyrics automatically**, in this order: LRCLIB (synced) → NetEase (synced, strong for J/K/C-pop) → lyrics.ovh → Genius → AZLyrics → SongLyrics.
- **YouTube uploads by label channels** (HYBE LABELS, 1theK, SMTOWN…): the artist and title are read from the video title, e.g. `ILLIT (아일릿) 'It's Me' Official MV`.
- **Wrong lyrics?** **⋯ → Pilih lirik lain** lists every version found (LRCLIB, NetEase) with its language and first line; your pick is kept for that song. Lyrics in the title's language come first automatically: a K-pop MV with Hangul in its title gets the Korean lyrics, not the Japanese version.
- **Offline cache**: every song is saved in `%APPDATA%\LyricGlass\lyrics` (one JSON file per song) and is never downloaded twice.
- **Romanization** shown under each line, or instead of it:
  - Korean (Revised Romanization with sound rules)
  - Japanese (kanji need the Japanese language installed in Windows; otherwise NetEase romaji is used)
  - Mandarin (Pinyin) and Cantonese (Jyutping)
  - Arabic, Persian and Urdu
- **Karaoke sweep** through the current line, smooth eased scrolling, synced to the screen refresh.
- **Timing tools**
  - **−0.5 / +0.5** buttons beside the music controls shift the lyrics for this song.
  - **⚡ Auto sync** for music videos with a longer intro: replays the song from the start, listens to the audio (nothing is recorded or sent anywhere) and moves the lyrics to where the music and the first word really start.
  - **⟳ Tap sync** for lyrics without timing: press Space (or click) as each line starts, ⌫ = back, Enter = save, Esc = cancel.
- **Click a lyric line** to jump the song there. **Space** = play / pause.
- **Glass that follows Windows**: the tint follows your taskbar / accent color and light or dark mode, and changes live when you change the theme.
- **Display settings** (⋯ → Tampilan): panel or 1–2 line bar mode, fullscreen (F11), number of lines (or automatic: the text grows with the window), animation speed, lyric color, karaoke highlight color, glass strength, and an optional Spotify-style player bar with album art.
- Click-through lock, auto-hide when the music stops, tray icon.

## LyricGlass Pro
The free version keeps everything above except these, which need **LyricGlass Pro** (Rp 49.000, one-time payment, lifetime, 1 code for 2 PCs):
- Spotify-style player bar with album art
- Custom lyric and karaoke highlight colors
- ⚡ Auto sync and the −0.5 / +0.5 timing buttons
- Fullscreen (F11)
- Searching with the artist/title from a YouTube video title (label channels)

Buy it from **⋯ → Upgrade ke LyricGlass Pro** (paid through [Mayar](https://sandy-mind.myr.id/app/lyricglass-pro); the license code is emailed to you), paste the code and press **Aktifkan**. Pro then works offline. **Lepas lisensi** frees the PC so the code can be used on another one.

![Player bar](docs/player-bar.png)

## Controls
| | |
|---|---|
| Drag | Move the window (edges resize) |
| Click a line | Seek to that line |
| Space | Play / pause |
| ← / → | Shift lyrics by 0.1 s |
| F11 / Esc | Fullscreen / leave fullscreen |
| Right-click or ⋯ | Settings |
| Middle-click | Play / pause |

## Notes
Winamp (2.x–5.9 and WACUP) is read directly from its window, because it doesn't report to Windows' media controls; its title format should start with "Artist - Title" (the default).

Lyrics are fetched from public lyric sites at the moment you play a song and are kept only on your PC. All lyrics belong to their respective authors and publishers.

This repository only hosts the downloads and the update feed. Report problems in [Issues](https://github.com/sandymind/lyricglass-releases/issues).
