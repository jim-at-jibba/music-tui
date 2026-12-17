# Rendering artwork in a Bubble Tea TUI in Ghostty

Research for [#4](https://github.com/jim-at-jibba/music-tui/issues/4). Checked 2026-12-17.

## Question

How can a Bubble Tea app show a Track's embedded artwork in Ghostty? Options are the Kitty graphics protocol, Sixel, or half-block fallbacks. Which Go libraries do this, how do they work with Bubble Tea's renderer (redraw, scrolling, clearing images), and what are the known pitfalls?

## Short answer

**Use Bubble Tea v2.3.0 or later and its built-in `View.Images`.** You don't need a third-party image library or hand-written escape codes.

Bubble Tea v2.3.0 (released 2026-12-09) added native images. Put an `image.Image` in `tea.View.Images` with a cell position and size. Bubble Tea then detects the terminal and draws the image the best way it can:

- Kitty graphics in Ghostty, using Unicode placeholders.
- Sixel or iTerm2 images in terminals that support them.
- Colored half blocks (`▀`) everywhere else.

The fallback for terminals without graphics is built in. The current release is v2.4.1 (2026-12-16), with module path `charm.land/bubbletea/v2`.

Sources: [v2.3.0 release notes](https://github.com/charmbracelet/bubbletea/releases/tag/v2.3.0), [`image.go` @ v2.4.1](https://github.com/charmbracelet/bubbletea/blob/v2.4.1/image.go), [`examples/image`](https://github.com/charmbracelet/bubbletea/blob/v2.4.1/examples/image/main.go), [`go.mod`](https://github.com/charmbracelet/bubbletea/blob/v2.4.1/go.mod).

## Findings

### 1. Bubble Tea v2 has first-class images

The API lives in [`image.go`](https://github.com/charmbracelet/bubbletea/blob/v2.4.1/image.go):

- **`tea.Image{Image, Key, X, Y, Width, Height, Fit, Clip}`**
  - `X`/`Y` are the cell position from the view's top-left.
  - `Width`/`Height` are the box size in cells. If you set only one, the other follows the aspect ratio.
  - `Fit` is `FitContain` (the default), `FitCover` or `FitStretch`.
  - `Clip` keeps an image inside a scrolled viewport or panel. An empty clip hides it.
- **The image covers its box.** Text in the view's `Content` under the box is hidden, but its background color fills any transparent area. You must leave blank space in `Content` for the image. In inline mode the view is only as tall as its content.
- **Lifecycle.** "Bubble Tea sends the picture to the terminal once and only moves or removes it after that, for as long as the same picture stays in the view." To move an image, change X/Y. To hide it, leave it out of `View.Images`.
- **Identity.** A picture is recognized by its `image.Image` value. If you build a new value for the same picture on each render, set `Key` so the image isn't uploaded again.
- **Detection.** `tea.ImageSupportMsg{Protocol, CellWidth, CellHeight}` arrives after the first view that contains an image, or after `tea.RequestImageSupport`. `msg.ImageSize(img, w, h)` returns the cell box, so you can reserve rows for it. The check waits up to 1 s for replies (`imageQueryTimeout` in [`image_detect.go`](https://github.com/charmbracelet/bubbletea/blob/v2.4.1/image_detect.go)).
- **Forcing a protocol.** `tea.WithImageProtocol(tea.ImageProtocolHalfBlocks | Kitty | Sixel | ITerm2)` ([`options.go`](https://github.com/charmbracelet/bubbletea/blob/v2.4.1/options.go)). This helps with testing the fallback and gives users an escape hatch.

### 2. How Bubble Tea draws Kitty images, and why it works with the renderer

[`image_render.go`](https://github.com/charmbracelet/bubbletea/blob/v2.4.1/image_render.go):

- It sends the picture once with `a=T` (transmit and put), `U=1` (**virtual placement**), PNG format, direct transmission and chunking. It then fills the image's cells with the Unicode placeholder `U+10EEEE`. The low byte of the image ID goes in the foreground color and the high byte in a diacritic.
- Because the image lives in ordinary text cells, Bubble Tea's cell-diffing renderer moves, redraws and erases it like any other text. You don't have to track pixel overlays, and redraws don't leave "ghost" images.
- Image IDs get a random high byte (`kittyImageBase`), so two programs on screen don't overwrite each other's images.
- When a picture leaves the view, it is deleted with `a=d,d=I` (deleting the image data too). On a switch between the main and alt screens, all images are deleted and uploaded again. Kitty keeps a separate image store per screen.
- Inside tmux, the sequences are wrapped for passthrough. When tmux passthrough is off (tmux's default), Bubble Tea falls back to half blocks ([PR #1933](https://github.com/charmbracelet/bubbletea/pull/1933)).

Sixel and iTerm2 images are drawn as an overlay. The renderer redraws them when they move or when text is written over them (`drawImagesOver`). Sixel leaves the screen's last row empty because drawing there scrolls most terminals (`ImageProtocolSixel` doc comment).

### 3. The Kitty spec supports this approach

[Kitty graphics protocol](https://sw.kovidgoyal.net/kitty/graphics-protocol/):

- **Unicode placeholders.** You create a virtual placement with `U=1` plus rows and columns, then print `U+10EEEE` with row and column diacritics. The image ID goes in the foreground color. The stated motivation is that this "allows using images inside any host application that supports Unicode" (tmux, vim). Such images "cannot be manipulated using graphics commands". To move or remove them, you change the placeholder text.
- **Clearing.** A terminal reset, an alt-screen switch and `ESC[2J` clear images. Other erase commands do not, so you need explicit delete commands for ordinary placements. Placeholders avoid this problem.
- **Deleting.** `d=i`/`d=I` deletes by ID. Uppercase also frees the stored data. Virtual placements can only be deleted with `d` = `i`/`I`/`r`/`R`/`n`/`N`.
- **Detection.** Send `a=q`, then a DA1 request. If DA1 answers but `a=q` doesn't, the protocol is unsupported. Bubble Tea does exactly this.
- **Chunking.** Base64 data is sent in chunks of at most 4096 bytes, with `m=1` on every chunk except the last.

### 4. Ghostty

- Ghostty implements Kitty graphics, including Unicode placeholders and virtual placements. See [`src/terminal/kitty/graphics_unicode.zig`](https://github.com/ghostty-org/ghostty/blob/main/src/terminal/kitty/graphics_unicode.zig): "Kitty graphics protocol unicode placeholder, virtual placement feature". Bubble Tea's docs name Ghostty as a Kitty-graphics terminal (`ImageProtocolKitty` comment).
- **Ghostty does not support Sixel.** PR #1933 describes Ghostty as "a terminal without Sixel". Kitty graphics is the only high-resolution route in Ghostty.

### 5. Alternatives (not recommended)

- **[`charmbracelet/x/ansi/kitty`](https://github.com/charmbracelet/x/tree/main/ansi/kitty), `ansi/sixel`, `x/mosaic`.** These are the low-level encoders Bubble Tea uses internally (`mosaic` does half blocks). Only use them if you need something `View.Images` can't do. Known bug: `kitty.EncodeGraphics` sends no image data when `Transmission` is unset ([x#1016](https://github.com/charmbracelet/x/issues/1016), open). Always set `Transmission: kitty.Direct`.
- **[`blacktop/go-termimg`](https://github.com/blacktop/go-termimg).** Supports Kitty, Sixel, iTerm2 and half blocks, and has a Bubble Tea gallery demo. Its README says its "Kitty Unicode placeholder/relative placement features are currently under construction and not recommended for production use". Its author reported a lot of trouble keeping layout and redraw working in Bubble Tea v2. Lip Gloss was mangling the image escape codes ([bubbletea#163](https://github.com/charmbracelet/bubbletea/issues/163)).
- **Hand-rolled escape codes in the `View()` string.** Lip Gloss measures and wraps strings and can corrupt the escapes (same thread). A screen overlay that isn't a placeholder also doesn't fit the cell-diffing renderer. Avoid this.

## Pitfalls for music-tui

1. **Pin `charm.land/bubbletea/v2` to v2.3.0 or later.** The image API is about a week old, so expect fixes to keep coming. v2.4.0 already fixed tmux detection and late replies ([#1934](https://github.com/charmbracelet/bubbletea/issues/1934)).
2. **Layout is in absolute view cells.** Bubble Tea doesn't place images inside Lip Gloss layout. Render the artwork panel as blank cells of the right size, then work out its X/Y from your layout (for example, the left panel's width plus a border). Use `Clip` if the panel scrolls.
3. **Decode once, cache per Track.** Artwork comes from Tags. Decode the embedded PNG/JPEG with `image.Decode` after importing `image/png` and `image/jpeg`. Keep the decoded `image.Image` in the model so its value stays the same across renders. Otherwise set `Key` to something like path plus mtime. If you don't, every render uploads it again. The upload is the fitted box size, not the source size, but it is still wasted work.
4. **Use the same artwork box for every Track.** For example, a 20×10 cell box with `FitContain` keeps the layout steady while you move through the list.
5. **Toggling the alt screen** uploads all images again. That's fine, but avoid toggling often.
6. **Quitting.** Open [#1909](https://github.com/charmbracelet/bubbletea/issues/1909): `tea.Raw` output sent just before `tea.Quit` is written after the alt screen is left. This only matters if you hand-write Kitty deletes with `tea.Raw`. Using `View.Images` avoids it.
7. **The 1 s detection** delays the first image only in terminals that don't answer the queries. Ghostty answers straight away.
8. **tmux.** If the user ever runs the app inside tmux, it needs `set -g allow-passthrough on`. Without it, the art drops to half blocks.

## Recommendation

- **Primary path.** Show artwork with Bubble Tea v2 `tea.View.Images` and let it auto-detect the protocol. In Ghostty it uses Kitty graphics with Unicode placeholders, which is the most robust approach with a diffing renderer.
- **Fallback.** Use Bubble Tea's own half-block rendering, which is automatic. Read `ImageSupportMsg.Protocol` so the UI can adapt. When it reports `ImageProtocolHalfBlocks`, use a smaller box or show text (for example `♪ artwork: 600×600 PNG`). Add a CLI flag or config setting such as `--artwork=auto|halfblocks|off`, mapped to `tea.WithImageProtocol` or to hiding art. This helps with testing and with odd terminals.
- **Avoid** third-party image libraries and raw escape sequences in `View()`.

## Open questions

- **Reading and writing artwork in Tags.** Which Go library reads and writes the `covr` atom in `.m4a` files and `APIC` frames in MP3s? This belongs to the tag-writing decision. Rendering only needs the bytes and an `image.Decode`.
- **Artwork editing UX.** Where does a new image come from (a file path, a URL from an AI Suggestion, clipboard)? Should it be resized or re-encoded before it is written to Tags, given that the MP3 player may have limits on artwork size or format?
- **Oilsky M308 artwork support.** Does the player show embedded art at all, and which formats and sizes? This decides whether Sync should strip or downscale artwork on the Card.
