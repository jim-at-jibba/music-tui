# Writing MP4 and ID3 Tags and Artwork from Go

Ticket: [#2](https://github.com/jim-at-jibba/music-tui/issues/2). Researched 2026-12-17.

## Answer

**Stay in Go. Use [`go.senan.xyz/taglib`](https://github.com/sentriz/go-taglib) (go-taglib).** It is TagLib 2.1.1 compiled to WebAssembly and run inside the Go process by the [wazero](https://github.com/tetratelabs/wazero) runtime, so there is **no cgo and no external binary**. It reads and writes every Tag we need (Title, Artist, Album, Album Artist, Genre, Year, Track number) and embedded Artwork, for both `.m4a` (MP4 atoms) and `.mp3` (ID3v2), without re-encoding audio. I tested it on copies of real Library Tracks: writing took 7–50 ms on 1–2 h files, and the decoded audio was bit-identical afterwards.

Python with mutagen is **not markedly better** for this job. Its one real advantage is that it can write **ID3v2.3**, and go-taglib can't (see [Open questions](#open-questions)). That gap is narrow, and a pure-Go library can fill it if the Card's player ever needs it. It doesn't justify a second language.

## Options compared

| Option | MP4 read/write | ID3 read/write | Artwork | Deps | Status |
|---|---|---|---|---|---|
| **go-taglib** (`go.senan.xyz/taglib`) | ✅ / ✅ | ✅ / ✅ (writes v2.4 only) | ✅ read + write, any index | Pure Go + embedded Wasm, no cgo | v0.15.1, pushed 2026-12-11, LGPL-2.1 |
| `dhowden/tag` | ✅ / ❌ | ✅ / ❌ | read only | Pure Go | Read-only by design, last push 2024-07 |
| `n10v/id3v2` (formerly `bogem/id3v2`) | ❌ | ✅ / ✅ (v2.3 **and** v2.4) | ✅ (APIC) | Pure Go | v2.1.4 (2023-02), MIT, quiet |
| `abema/go-mp4` | box-level only | ❌ | you build `covr` yourself | Pure Go | v1.8.0 (2026-12), MIT. Low-level box parser/builder, so you'd write your own ilst editor and fix `stco`/`co64` offsets |
| `Sorrow446/go-mp4tag` | ✅ | ❌ | ✅ | Pure Go | Upstream repo is gone (GitHub 404). Only forks remain |
| `wtolson/go-taglib` | ✅ | ✅ | ❌ | **cgo** + system TagLib | Abandoned (last push 2021-04) |
| `ffmpeg -c copy` | ✅ | ✅ | ✅ (`-disposition attached_pic`) | External binary | Rewrites the whole file to a new path every time |
| AtomicParsley (`wez/atomicparsley`) | ✅ | ❌ | ✅ | External binary, not installed | Last release 2024-06, GPL-2.0, MP4 only |
| Python **mutagen** | ✅ / ✅ | ✅ / ✅ (v2.3 or v2.4) | ✅ | Python runtime | 1.48.1 (2026-06), GPL-2.0, very mature |

Sources: the GitHub repos linked above (README, `gh api repos/...` metadata, release tags), the [go-taglib README](https://github.com/sentriz/go-taglib#readme), the [mutagen ID3 docs](https://mutagen.readthedocs.io/en/latest/user/id3.html) (`ID3.save(v2_version=3)`, default 4) and the [n10v/id3v2 README](https://github.com/n10v/id3v2) ("Implementation of ID3 v2.3 and v2.4 in native Go").

### Why go-taglib wins

- **One library for both formats.** The API is the same for MP4 and ID3: `ReadTags`, `WriteTags(path, map[string][]string, opts)`, `ReadProperties`, `ReadImage`, `WriteImage`, `WriteImageOptions`. Tags use TagLib's format-neutral property names (`TITLE`, `ARTIST`, `ALBUM`, `ALBUMARTIST`, `GENRE`, `DATE`, `TRACKNUMBER`), and TagLib maps them to `©nam`/`©ART`/`©alb`/`aART`/`©gen`/`©day`/`trkn` atoms or to `TIT2`/`TPE1`/... frames.
- **No cgo**, so `go build` stays simple. The `.wasm` is embedded in the package, and the bundled binary has [build attestations](https://github.com/sentriz/go-taglib/attestations/).
- **TagLib is the reference implementation** used by players and taggers everywhere (Picard, Strawberry, Clementine, KDE). Its MP4 writer handles the hard part: when `moov` grows, it shifts `mdat` and rewrites the `stco`/`co64` chunk offsets.
- **Extras we'll want anyway.** `ReadProperties` returns the duration, codec, bitrate and image metadata without loading image bytes. That's useful for the Library scan and for spotting unplayable audio.
- `WriteTags` merges by default. The `taglib.Clear` option removes Tags that aren't in the map.

## Empirical tests

These ran on copies in `/tmp`. The originals in `~/Desktop/music` weren't touched: the MD5 of `A little sound - D&B360.m4a` was unchanged after the run. Machine: Apple Silicon Mac, APFS SSD, Go 1.27.2, go-taglib v0.15.1.

Sample Track layout (`A little sound - D&B360.m4a`, 151 MB, 1h00m): the top-level atoms are `ftyp`, `moov` (2.28 MB), `free` (8 B), `mdat`. So **`moov` comes before `mdat`** (ffmpeg "faststart" layout), which means any write that grows `moov` must shift the whole audio payload. The existing artwork is a 1.4 MB PNG in `covr`, which ffprobe reports as an `attached_pic` stream.

| Test | Result |
|---|---|
| Read Tags + properties + artwork, cold start (Wasm compile, then cached on disk under `$TMPDIR/go-taglib-wasm-<uid>`) | 115 ms |
| Same read, warm | 5–10 ms |
| Write all 7 text Tags to 151 MB `.m4a` | **10 ms**. `moov` size unchanged (TagLib reused padding). ffprobe shows the expected `title`/`artist`/`album`/`album_artist`/`genre`/`date`/`track` |
| Replace artwork with a **5.8 MB PNG** on 256 MB / 1h51m `.m4a` (moov grows 2.7 → 7.1 MB, so `mdat` is shifted) | **49 ms**. Then decoded-audio MD5 identical and full decode with no errors |
| Replace 1.4 MB PNG with 99 KB JPEG (shrink) | 7 ms. MIME type now `image/jpeg` |
| Write Tags + JPEG artwork to 20 MB `.mp3` | 32 ms + 7 ms. Writes an **ID3v2.4** header (`49 44 33 04 00`). APIC "Front Cover", audio MD5 identical |
| Filename with `**`, `&`, `..`, `é`, spaces | Works |
| Test binary size | 7.6 MB |

For comparison, `ffmpeg -i in.m4a -map 0 -c copy -metadata ... out.m4a` on the 256 MB file took **0.68 s** and needs a second full-size file. It's usable, but about 15× slower and clumsier, and you have to pass artwork and per-format metadata mappings on the command line.

Speed isn't a concern with any in-process option: for a 1–2 h Track, the write cost is dominated by moving the audio when `moov` grows, which happens at SSD speed.

## Caveats and how to handle them

1. **Writes are in place, not atomic.** TagLib modifies the file directly. A crash mid-shift could corrupt a Track, and the Library is the source of truth. To guard against this, clone the Track with APFS `clonefile` (`golang.org/x/sys/unix.Clonefile`, which is instant and uses no extra space until written), write the Tags to the clone, re-read and verify it, then `rename` it over the original. On a 256 MB file this costs only the write itself.
2. **ID3v2.4 only.** go-taglib calls `FileRef::save()`, which in TagLib 2 writes ID3v2.4 for MPEG files, and it has no option for v2.3. That's fine for the Library. Whether it's fine on the Card depends on the player (see the open questions).
3. **Front cover only by default.** `WriteImage` writes index 0 as "Front Cover" and auto-detects the MIME type. `WriteImageOptions` sets the index, type, description and MIME type.
4. **Junk Tags from conversions.** The ffmpeg-converted `.mp3` carries `MAJOR_BRAND`, `MINOR_VERSION`, `COMPATIBLE_BRANDS` and `ENCODING` as TXXX frames. Writing with `taglib.Clear` and an explicit map would strip them if we want clean Tags.
5. **LGPL-2.1.** This is fine for a personal tool. Static linking into a distributed binary would carry LGPL relinking obligations, but they don't matter here.
6. **Format detection is by extension** (TagLib `FileRef`). A file whose extension lies, like the earlier MP3-in-MP4 `.mp3`, would be opened with the wrong parser. The current `Anderson paak - Tiny Desk.mp3` has been reconverted and is now a real MP3 stream, though it still has MP4-ish TXXX junk. The scan should compare `ReadProperties().Format` with the extension and flag mismatches as "unplayable/odd" rather than writing to them.

## If we went with Python + mutagen instead

mutagen is excellent and the most battle-tested option outside TagLib itself. If we ever needed it, it would fit alongside the Go app like this:

- Ship a small `tagger.py` sidecar, run with `uv run` against a pinned `mutagen`. Go would spawn it once as a long-lived subprocess and talk newline-delimited JSON over stdin/stdout (`{"op":"write","path":...,"tags":{...},"art":"<path>"}`). The Bubble Tea app would wrap that in a `Tagger` interface so the rest of the code doesn't know it's Python.
- Costs: a Python runtime dependency, a second toolchain, process lifecycle and error marshalling, and two places where Tag-name mappings live.

**It isn't worth it.** go-taglib already covers every Tag and both formats in process, and it's fast. mutagen's only practical advantage for us is ID3v2.3 output, and `n10v/id3v2` provides that in pure Go if we need it.

## Recommendation

- Use **go-taglib** for all Library Tag reads and writes (`.m4a` and `.mp3`) behind a small `Tagger` interface in the Go app: `Read(path) (Tags, Artwork, Props)` and `Write(path, Tags, *Artwork)`.
- Make writes safe with clone → write → verify → rename.
- Don't use ffmpeg, AtomicParsley or Python for tagging. Keep ffmpeg for remediation work only, if we decide to do any (for example converting the `.mp4` video).

## Open questions

- **Does the Oilsky M308 read ID3v2.4, and does it play AAC `.m4a` at all, and with MP4 Tags and artwork?** Cheap players often read only ID3v2.3 and MP3. If the M308 is MP3-only, Sync would have to transcode `.m4a` to `.mp3` on the way to the Card, and that changes Sync's design, speed and change-detection. If it needs v2.3, Sync can rewrite the Card copy's Tags with `n10v/id3v2` (`SetVersion(3)`). This needs its own ticket.
- **Artwork size and format for the player.** Current artwork is 1.4 MB PNGs. Many players only show baseline JPEGs under a certain resolution. Should Sync downscale or convert artwork on the Card copy?
- **Is `Year` stored as a full date?** TagLib's `DATE` maps to `©day`/`TDRC`, and we'd write just `YYYY`. That's fine unless we want full dates.
