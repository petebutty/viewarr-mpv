# Viewarr mpv

A plugin for [Previewarr](https://github.com/petebutty/previewarr) that adds the **mpv** player, as a second player next to Previewarr's built-in one.

mpv used to be inside Previewarr; it's a plugin since 0.33.0, which made Previewarr about 44 MB smaller for everyone who doesn't use it. Without this plugin everything plays in the built-in player, and the mpv choice and **Switch to mpv** don't show.

It has no screens or icon of its own: it only carries mpv's libraries, which Previewarr loads when you play something in mpv.

## Install

In Previewarr: **Settings → System → Plugins → Viewarr mpv → Install**. Previewarr downloads the newest release from this page, checks it's signed with the same key as Previewarr, and Android asks you to confirm. If you used mpv before 0.33.0, your mpv settings carry on as they were.

## What's inside

- [mpv](https://mpv.io) and [FFmpeg](https://ffmpeg.org), as built for Android by [libmpv-android](https://github.com/jarnedemeulemeester/libmpv-android) (`dev.jdtech.mpv:libmpv` 0.5.1)
- The plugin has no code of its own, only a build file that packages those libraries. It lives in the [Viewarr repository](https://github.com/petebutty/viewarr) (`mpvplugin/`), from Viewarr 0.33.0 on

## Licence

GPL-3.0 (see `LICENSE`), as Viewarr. The FFmpeg inside is built as "GPL version 3 or later", and mpv (0.40.0) is built against it, so the plugin as a whole is under the GPL version 3. It also carries dav1d (BSD 2-clause) and Mbed TLS (Apache-2.0). The source of each is available from its project; the build scripts are in libmpv-android, linked above.
