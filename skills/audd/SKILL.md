---
name: audd
description: Identify the song in an audio or video file, a URL, a folder of clips or a long recording with the AudD music recognition API through the audd CLI. Use when asked what song plays in a clip, reel, TikTok or video, to name a sound, to find where in the track a clip starts, or to build a tracklist of a mix.
---

# AudD

Song recognition from audio and video, Shazam-style, against a database of 160 million songs. Written for `audd` 0.2.0.

If the command is missing, install it:

```bash
mise use -g github:AudDMusic/audd-cli
```

It reads its token from `AUDD_API_TOKEN`. Without one, `--token test` allows 10 standard calls a day. Billing is per request: 1 per standard call, 1 per 12 seconds scanned with `--enterprise`. Results are cached by file contents, so asking again about the same file is free.

## One clip

```bash
audd recognize clip.mp4
audd recognize clip.mp4 --at 0:20
audd recognize clip.mp4 --return spotify,apple_music
audd recognize clip.mp4 --fields result.artist,result.title,result.timecode
```

Video files work directly. The standard call hears only the first 12 seconds, so when the intro is speech or noise, send a later moment with `--at` (needs ffmpeg). `timecode` is where in the song the clip plays. `--return` adds Spotify, Apple Music, Deezer or MusicBrainz blocks with track links and IDs.

No match is `"result": null` with exit 0. Try another `--at` before giving up: a voice-over or a sped-up edit can hide the song in one window and not the next.

## A whole recording

```bash
audd recognize mix.mp3 --enterprise --dry-run
audd recognize mix.mp3 --enterprise --limit 20 --tracklist
```

Scans every 12-second chunk and returns each match with its position. Needs `--limit` (chunks per file, or `none`); `--dry-run` prints the cost without sending anything.

## A folder

```bash
audd recognize ./clips --max-files 50 --dry-run
audd recognize ./clips --max-files 50 --yes
```

One JSON line per file, then a summary line. An interrupted batch resumes with `audd jobs resume <id>`.

## Output and failures

Piped output is JSON. Exit 2 is bad input or a missing ffmpeg, 3 a missing or rejected token, 4 a quota or plan limit, 5 a network or server error (retry once), 6 a safety bound such as a missing `--limit`, `--max-files` or `--yes`. `audd docs cli` prints the full reference.
