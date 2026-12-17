# What the Oilsky M308 supports

Research for [#3](https://github.com/jim-at-jibba/music-tui/issues/3). Question: what formats, Tags, artwork, browsing model and Card limits does the Oilsky M308 have, and does Sync need to convert or restructure files on the Card?

Researched 2026-12-17.

## Short answer

The M308 is **not a firmware MP3 player — it is a small Android 9 phone-like DAP** that runs ordinary Android music apps (FiiO Music and AIMP preinstalled). That makes it far more forgiving than a generic budget player:

- AAC `.m4a`, MP3, FLAC, ALAC, WAV and more are listed as supported. **Sync does not need to convert the Library's AAC `.m4a` Tracks.**
- Its music apps read embedded Tags and artwork and let you browse **by Artist, Album, Genre and by folder**. So Tags matter more than folder layout. A simple `Artist/Album/` (or `Album/`) layout on the Card is a nice-to-have, not a requirement.
- The Card can be **FAT32 or exFAT**, with microSD up to 1 TB. A 64 GB card is bundled.

**Confidence: medium-high** on the device class (Android 9), format list and filesystems. Several independent sources agree, though none is an official Oilsky page. **Medium** on Tag/artwork browsing: it comes from the app vendor and manual mirrors, and nobody has tested the M308 with `.m4a` artwork specifically. **Low / unconfirmed** on MP3-in-MP4 files and on the exact quirks of the media scanner.

## Findings

### What the device is

- Android 9.0, octa-core 1.5 GHz, 2 GB RAM, 16 GB internal storage, 2.8" 480×640 touchscreen, ESS9018Q2M DAC, Bluetooth 4.1 (SBC/AAC/LDAC), USB-C. [ftomitar/oilsky-m308 README][gh], [HiFi Oasis review][hifioasis] ("Custom Android 9.0").
- It ships with **FiiO Music and AIMP** preinstalled, plus Spotify, Tidal and Kindle. Google Play works. A reviewer also used Symfonium, which "scanned the card quickly". Poweramp failed to get microSD access permission. [Tech Tactician hands-on][tt]
- Oilsky has no first-party product or support site I could find. The "manual" that circulates is mirrored on manuals.plus under several Amazon ASINs and AliExpress IDs (B0FVSJNJ67, B0GFCL9493, B0FN46WNVD, …). manuals.plus returned 403 to direct fetches, so the manual claims below come from search-result extracts of those pages, not a full read.

### Audio formats

- Listed audio: **MP3, WAV, APE, FLAC, AAC, ALAC, DSF, DFF, ISO, DTS**, PCM up to 192 kHz/24-bit, DSD up to DSD512. Every source repeats this list word for word: [README][gh], [Tech Tactician][tt], [HiFi Oasis][hifioasis] and the manual mirrors.
- Listed video: AVI, MKV, RMVB, MP4, MPG, MOV. Listed images: JPEG, BMP, GIF, PNG. [README][gh]
- **AAC in `.m4a`:** "AAC" is listed, and on Android `.m4a` is the standard AAC container. FiiO Music's own format list names ALAC but not "M4A" explicitly ([FiiO beta announcement][fiio-beta]). AIMP plays M4A on Android (general knowledge, not checked against an AIMP page). → **Plays; no conversion needed.** Confidence: medium-high.
- **MP3-in-MP4 (`.mp3` file that is actually an MP4 container):** unconfirmed. Whether it plays depends on the app: some sniff the container, others trust the `.mp3` extension and fail. I tried to check Android 9's MP4 extractor source, but the AOSP GitHub mirror is gone. → Treat as **unplayable / flag it**, which matches the map's "unplayable audio is flagged" decision.
- **`.mp4` video:** Android files it under video, not audio, so a music app's library won't list it. It is skipped anyway as non-audio.

### Tags, artwork and browsing

- The manual mirrors say the library can be browsed **by album, artist, genre or folder**, with sort options including name, first letter, year, album, style/genre, folder, sample rate and format. The manual's playback screen shows album art, title and artist. [manuals.plus mirror][mp1]
- FiiO Music (the default player) officially supports playing "all songs, by album (sorted by track number), artist, genre, folder and custom playlists" and shows album art, including in folder view since v1.2.0. [FiiO announcement][fiio-news], [FiiO Music 1.2.0 release notes][fiio-120]
- A third-party review of FiiO Music notes that it browses by a **limited set of Tags: songs, artist, album, genre** (no composer). [The Well-Tempered Computer][wtc] This fits the Tag set music-tui edits.
- Album art is "readable" on the screen. [Tech Tactician][tt]
- To rescan in FiiO Music: Settings → Scan for music → Scan all / selected folder(s). [manuals.plus mirror][mp1] **After a Sync, the user may need to rescan.**
- Not confirmed on this device: reading of MP4 `covr` artwork in `.m4a` specifically, Album Artist grouping, and Track-number sorting for `.m4a`. Android players read these as a matter of course, but no M308-specific source tests them.

### Card (SD) limits

- microSD/TF up to **1 TB**. The 64 GB card is bundled. [Tech Tactician][tt], [HiFi Oasis][hifioasis]
- Filesystem: the manual mirrors list **FAT32, exFAT (and NTFS)**. Troubleshooting says "Ensure the SD card is formatted to FAT32 or exFAT (FAT32 is perfectly supported)". [manuals.plus mirrors][mp2]. An AliExpress "wiki" page says FAT32 ≤32 GB / exFAT above. That is lower trust, but it doesn't contradict the manual.
- Transfer: the manual says to copy music folders into the **root or a `Music` folder**. [manuals.plus mirror][mp2] Over USB the device appears as MTP. Because the user will put the Card in the Mac directly, MTP doesn't matter.
- I found **no documented limits** on file or folder count, path length or character set. Android on FAT32/exFAT has the usual vfat limits (see below).

## Recommendations for Sync (safe defaults)

1. **Copy files byte-for-byte; never transcode.** Every real Track in the Library is AAC `.m4a`, which the device plays.
2. **Write under a single root folder** on the Card, e.g. `Music/<Album Artist or Artist>/<Album>/<original filename>`. The manual recommends `Music/`, folder view stays usable, and Sync gets a clear area it owns (it can delete there safely without touching anything else on the Card).
3. **Keep the original Library filename** (the map says Library filenames never change), but **sanitise names written to the Card**. Replace characters that FAT32/exFAT reject (`\ / : * ? " < > |` and control characters), trim trailing dots and spaces, and keep each name ≤255 UTF-16 units. On FAT32, also keep files under **4 GiB**. The current 1–2 h AAC mixes are well under that, but Sync should check rather than assume.
4. **Don't create macOS junk on the Card.** Finder copies create `._*` AppleDouble files on FAT/exFAT, and Android music scanners can list these as broken tracks. A plain Go `io.Copy` with no extended attributes avoids them. Sync could also ignore or remove `._*` files inside its own folder.
5. **Tags carry the browsing.** Tags must be written before the Track is copied (edited Tracks get re-copied, as already decided). Set Album Artist for mixes so that Album views group correctly.
6. **Flag MP3-in-MP4 and video files** instead of copying them, as the map already decides. Converting them is the separate open question in the map.
7. Tell the user (in the TUI's post-Sync message) that they **may need to rescan** in FiiO Music.

## Open questions / could not confirm

- Whether FiiO Music/AIMP on the M308 show embedded **`.m4a` artwork** and honour **Album Artist** and **Track number** from MP4 atoms. These are very likely to work but untested. A 2-minute on-device test with one tagged `.m4a` would settle it.
- Whether the **MP3-in-MP4 `.mp3`** file plays on the device (app-dependent).
- Whether the bundled card is FAT32 or exFAT out of the box. It doesn't matter much if Sync sanitises for FAT32.

## Sources

[gh]: https://github.com/ftomitar/oilsky-m308/blob/main/README.md
[tt]: https://techtactician.com/oilsky-m308-android-dap-hands-on/
[hifioasis]: https://www.hifioasis.com/reviews/oilsky-m308-review-a-budget-android-dap/
[mp1]: https://manuals.plus/asin/B0FVSJNJ67
[mp2]: https://manuals.plus/ae/1005009304671645
[fiio-news]: https://www.fiio.com/newsinfo/75332.html
[fiio-beta]: https://www.head-fi.org/threads/fiio-music-android-beta-app-is-now-available.881364/
[fiio-120]: https://www.apkmirror.com/apk/fiio/fiio-music-2/fiio-music-2-1-2-0-release/
[wtc]: https://thewelltemperedcomputer.com/SW/Android/MediaPlayers/FiiO.htm

- [ftomitar/oilsky-m308 README (GitHub)][gh]: hardware/OS spec and format list (community project, high detail)
- [Tech Tactician hands-on][tt]: preinstalled apps, scanning behaviour, quirks (hands-on review)
- [HiFi Oasis review][hifioasis]: OS, storage (review)
- [manuals.plus M308 manual mirrors][mp1], [2][mp2]: browsing, sorting, filesystem, transfer (manufacturer manual, mirrored; read via search extracts only)
- [FiiO Music announcement][fiio-news], [beta post][fiio-beta], [v1.2.0 notes][fiio-120]: app browsing and artwork (app vendor)
- [The Well-Tempered Computer: FiiO Music][wtc]: Tag browsing limits (third-party review)
