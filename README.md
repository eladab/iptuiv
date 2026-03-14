# iptuiv

Tiny IPTV playlist browser for `.m3u8` files.

Requirements: `fzf`, `mpv`, `awk`, `bash`

It reads entries like:

```m3u8
#EXTINF:0 tvg-rec="7",News channel HD
#EXTGRP:General
http://example.com/stream/index.m3u8
```

and shows them in `fzf` as:

```text
News channel HD [General]
```

While the finder stays open, pressing `Enter`:

1. stops the previously started `mpv` process from this tool
2. starts a new `mpv` window for the selected channel

## Usage

```bash
iptuiv /path/to/playlist.m3u8
```

Optional:

```bash
MPV_ARGS='--volume=50' iptuiv /path/to/playlist.m3u8
```

You can also inspect the parsed output without launching the TUI:

```bash
iptuiv list /path/to/playlist.m3u8
```
