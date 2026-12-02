# Brickify

A music player for the **R36S** and similar 640x480 Linux handhelds running **dArkOS / ArkOS**, with a Spotify-style interface and **lyrics from plain `.txt` files**. It is built on [LÖVE](https://love2d.org/) 11.5, is controlled entirely with the gamepad, and works offline.


| Home | Player | Lyrics |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/85dade59-0b77-4b67-aea4-71156628f398" width="250" /> | <img src="https://github.com/user-attachments/assets/960cee6f-0fa1-4e20-b1ae-65111c2c3cc4" width="250" /> | <img src="https://github.com/user-attachments/assets/19bb2b2b-ba25-44de-aeed-3027a93d63df" width="250" /> |


## Features

- **Home:** greeting, shortcut tiles for Liked Songs and your recent albums, and shelves such as *Jump back in*, *Your playlists*, *Your artists* and *Your albums*
- **Search:** a search bar with an on-screen keyboard, results for songs, artists and albums, and a *Browse all* grid
- **Your Library:** filter chips for Playlists, Artists, Albums and Songs, with round artist images and a Liked Songs playlist
- **Album, artist and playlist pages** with a big play button, shuffle and a track list
- **Mini player** above the bottom bar, tinted from the album cover
- **Now Playing:** large cover, a background tinted from the artwork, progress, volume, shuffle, previous / next and repeat (off / all / one)

- **Lyrics:** a Lyrics card on Now Playing and a full lyrics screen, from `.txt` files next to your songs, either plain or synced to the music
- **Tags and cover art:** ID3 (MP3), FLAC and Vorbis (OGG) tags, embedded covers, and `cover.jpg` / `folder.jpg` files
- **Playlists from folders:** every music folder becomes a playlist
- **Duplicate detection:** the same song found through overlapping folders or copies is shown once
- **Built-in file manager** (Settings > Add music): browse your SD card, add a folder to the library, or copy songs in (with their lyrics)
- **Fast rescans:** tags are cached, so only new or changed files are re-read
- **Formats:** MP3, OGG, FLAC, WAV

## Install

1. Copy `Brickify.sh` and the `brickify` folder to the `ports` folder of your SD card (`/roms/ports`, or `/roms2/ports` for a second card).
2. Restart EmulationStation and launch **Brickify** from Ports.

The launcher uses PortMaster's `control.txt`, so PortMaster must be present, as it is on dArkOS.

## Adding music

Brickify looks for songs in `brickify/gui/music`, `/roms/music` and `/roms2/music`. You can also use **Settings > Add music** on the device to add a folder or copy songs in. Cover art is picked up from `cover.jpg` / `folder.jpg` in an album folder, or from art embedded in the files.

## Lyrics

Save the lyrics as a `.txt` file with the **same name as the song**, in the **same folder**. For `Hold The Sky.mp3` that is `Hold The Sky.txt` (`.lrc` works best):

```
By Album/
  01 Hold The Sky.mp3
  01 Hold The Sky.txt
  02 Another Song.mp3
  02 Another Song.txt
```

- **Plain lyrics:** just write the text. Blank lines make gaps between verses, and you scroll with the D-pad.
- **Synced lyrics:** start each line with a time, `[mm:ss]` or `[mm:ss.xx]`. The lyrics follow the song and the current line is highlighted:

```
[00:12.50]Up on the rooftops, the city is breathing
[00:17.00]Neon and static and the hum of the street
[00:22.00]
[00:24.30]I count the windows, one by one
```

An empty timed line shows three dots (an instrumental break). `[offset:+500]` shifts every line by 500 ms, and tags such as `[ar:...]` and `[ti:...]` are ignored. Files can be UTF-8 (with or without a BOM) or Latin-1, with Windows or Linux line endings.

On the Now Playing screen the **Lyrics** card shows the current line. Press **START** for the full lyrics screen, and **B** or **START** to come back. If a song has no lyrics file, the lyrics screen shows the exact filename to create. Lyrics are looked up when a song plays, so no rescan is needed.

## Controls

| | Browsing | Now Playing | Lyrics |
|---|---|---|---|
| **D-pad** | Move (left/right moves along shelves and tiles, and switches library chips) | Left/right seek, up/down volume | Up/down scroll, left/right seek |
| **A** | Open / play | Pause | Pause |
| **B** | Back | Back | Back to the player |
| **L1 / R1** | Switch tab | Previous / next | Previous / next |
| **X** | Shuffle play | Shuffle on / off | |
| **Y** | Like a song | Like | Like |
| **START** | Open Now Playing | Open lyrics | Back to the player |
| **SELECT** | Pause / play | Repeat mode | Repeat mode |

Hold **SELECT** for a second, or press **START + SELECT**, to exit. In the search keyboard: A types, Y deletes, X adds a space, START finishes and B closes. In the file manager: A opens a folder, B goes back, X adds or removes a library folder, Y marks and START copies the marked items. Settings > Button guide shows the main controls on the device.

## Run on a PC (for development)

Install LÖVE 11.5 and run:

```bash
love brickify/gui
```

Keyboard: arrows = D-pad, `Z` / `Enter` = A, `X` / `Backspace` = B, `A` = X, `S` = Y, `Q` / `W` = L1 / R1, `Tab` = START, Right Shift = SELECT, `Esc` = quit.

## Troubleshooting

Brickify writes a log to `brickify/log.txt` on every launch. If the app doesn't start, open an issue and include that file.

- **Buttons do nothing or are swapped:** Settings > Swap A and B buttons, or Settings > Controller setup.
- **A song doesn't play:** make sure it is MP3, OGG, FLAC or WAV (M4A / AAC is not supported).
- **Lyrics don't show up:** the file name must match the song exactly (apart from the ending). On Windows, turn on file name extensions so you don't end up with `Song.txt.txt`.

## Project structure

```
Brickify.sh              launcher shown in the Ports menu
brickify/
  love.aarch64           LÖVE launcher (aarch64)
  libs.aarch64/          LÖVE runtime libraries (aarch64)
  gui/
    main.lua             the app
    conf.lua             window configuration
    font*.ttf            Inter typeface (SIL OFL)
    music/               drop songs (and lyrics) here
  licenses/              licenses of the bundled components
  cover.png              logo
  gameinfo.xml, port.json, screenshot*.png
```

## Credits and licenses

- Brickify is released under the MIT license (`brickify/licenses/LICENSE.brickify.txt`).
- [LÖVE](https://love2d.org/) by the LÖVE Development Team, plus LuaJIT, libogg / libtheora (Xiph) and libmodplug, bundled as aarch64 builds under their own licenses (`brickify/licenses/`).
- [Inter](https://rsms.me/inter/) typeface by The Inter Project Authors, SIL Open Font License 1.1 (`brickify/licenses/LICENSE.inter.txt`).
- dArkOS and ArkOS by their respective maintainers.

Brickify is an independent project and is not affiliated with or endorsed by Spotify. It uses no Spotify code, logo or artwork; "Spotify-style" only describes the layout and look of the interface.
