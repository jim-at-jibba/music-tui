# music-tui

A personal tool for tidying the Tags of a local music Library and syncing a chosen part of it to an SD card for a portable MP3 player.

## Language

### Library

**Library**:
The single local folder of audio files the user manages. Its files' Tags are the source of truth for all metadata.
_Avoid_: Collection, source, catalogue

**Track**:
One audio file in the Library, even when it holds a whole multi-hour mix or set.
_Avoid_: Song, file, mix

**Album**:
The series or source a Track belongs to (e.g. "DnB360", "Tiny Desk"), not necessarily a released record.
_Avoid_: Collection, series, playlist

**Artist**:
The performer or DJ of a Track.
_Avoid_: Creator, DJ

**Tags**:
The metadata (title, artist, album, artwork, etc.) embedded inside an audio file.
_Avoid_: Details, metadata, info

**Suggestion**:
A proposed set of Tag values for a Track, produced by AI from its filename and web searches, that the user accepts, edits or rejects before anything is written.
_Avoid_: Guess, auto-tag

### Sync

**Card**:
The SD card, mounted on the user's Mac, that Sync writes to and the MP3 player later reads.
_Avoid_: Device, SD card, player, target

**Sync Selection**:
The persistent set of Tracks and Albums the user has marked to be on the Card.
_Avoid_: Playlist, queue

**Sync**:
Making the Card match the Sync Selection: copying new or edited Tracks and, after confirmation, removing deselected ones.
_Avoid_: Copy, export, transfer
