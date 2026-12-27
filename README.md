# PlayDVD

Lyrion Music Server (LMS) plugin to import DVDs / DVD ISOs into the library and play their audio titles.

## Features
- Library importer for `VIDEO_TS` folders, `.iso`/`.img` images and `.vob` files, stored as `dvd://` tracks (one virtual track per DVD title, `?title=N`). The importer has its own scan logic: it finds new, deleted and changed DVDs, as the core scanner does for files.
- Tags (artist, album, year, disc, cover) are derived from the folder name (default). Since 2.0.0, a Kodi NFO takes priority when found: `<iso name>.nfo`, then `movie.nfo` in the same folder, then `movie.nfo` in the parent folder (see `_doNfoMapping` in `Formats/DVD.pm`).
- Transcoding to FLAC / MP3 / WAV / PCM through `Bin/DVD-Transcode` (ffmpeg).
- The track info page lists the audio streams of the title.

## Requirements
- LMS 9.x
- `ffmpeg` and `ffprobe`
- `mplayer` (title discovery while scanning) and `lsdvd` (audio streams in track info)

## Installation
Copy this folder to the LMS `Plugins` directory as `PlayDVD` and restart LMS. A rescan imports the DVDs.

## Notes
- Transcode logs live in `<LMS prefs>/PlayDVD/remote_players`. The script defaults to `/config/prefs/PlayDVD` (Docker image layout); override with `PLAYDVD_BASEDIR`.
- A title is played from its start: the script takes no seek offset.
- Supported folder naming patterns are listed in `Formats/DVD.pm` (`_doAlbumArtistMapping`).

## Version
27.0.2

## Changelog

Versions are numbered by year since 27.0.1.

### 27.0.2
- Short description: "Add support for DVD-Video (VIDEO_TS, ISO, VOB) files".

### 27.0.1
- NFO tags fill the same Lyrion fields as a cue sheet scan, so DVDs merge with the CD tracks of their release: `comment`, `songwriter` (composer), `disc`, `totaldiscs`, `albumextid`; artist also as track and album artist.
- A disc count lower than the DVD's disc number is ignored (cue sheets counting the CDs only).
- `director` and the MusicBrainz id are no longer mapped.

### 2.0.0
- A Kodi NFO takes priority over the folder-name tags: `<iso name>.nfo`, then `movie.nfo` in the same folder, then `movie.nfo` in the parent folder. Mapped: artist, album, year (`originalyear`, else `year`, else `premiered`), genres, label (`studio`), comment (`tag`s), director, MusicBrainz album id. Without an NFO the folder-name parsing is unchanged.
- With an NFO the Discogs id is no longer used as album id (it blocked merging with the CD tracks of the same release); the MusicBrainz id groups them.
- Disc numbers are also read from names such as `GARWALL_DISC2.iso` and `...-vol01.iso`.
