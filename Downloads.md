# Downloads of the Daikatana 1.3 Project #

## Before downloading check out the [Patches](Patches) page if you are using v1.0. ##

## See [Installation](Installation) for further install instructions and on how/where to get the game data ##

# Downloads #

## Operating-System Specific Downloads ##
* [Windows 32-bit Beta version from 2024-12-24](https://github.com/maraakate/daikatana/releases/download/v12-24-2024/DK_EXE_122424_SLIM.EXE)
    * To download Pak5.pak (optional 32-bit textures) and Pak6.pak see Additional Maps and Textures or use the [Windows Auto-Updater](https://github.com/maraakate/dk_upd/releases/download/v0.4/dk_upd_v0.4.zip)
* [Windows 32-bit Beta version from 2024-12-24 with Pak5.pak and Pak6.pak](https://github.com/maraakate/daikatana/releases/download/v12-24-2024/DK_EXE_122424_FULL.EXE)
* [Windows 64-bit Beta version from 2024-12-24](https://github.com/maraakate/daikatana/releases/download/v12-24-2024/DK_EXE_122424_SLIM_x64.EXE)
* [Windows 64-bit Beta version from 2024-12-24 with Pak5.pak and Pak6.pak](https://github.com/maraakate/daikatana/releases/download/v12-24-2024/DK_EXE_122424_FULL_x64.EXE)
* [Linux 32-bit Beta version from 2024-12-24](https://github.com/maraakate/daikatana/releases/download/v12-24-2024/Daikatana-Linux-2024-12-24.tar.bz2)
* [Linux 64-bit Beta version from 2024-12-24](https://github.com/maraakate/daikatana/releases/download/v12-24-2024/Daikatana-Linux-2024-12-24-x64.tar.bz2)
* [FreeBSD 64-bit Beta version from 2024-12-24](https://github.com/maraakate/daikatana/releases/download/v12-24-2024/Daikatana-FreeBSD-2024-12-24-x64-tar.xz)
* [macOS/OSX build for 64bit Intel and Apple Silicon](https://macsourceports.com/game/daikatana)

## Additional Maps and Textures ##
* [pak6.pak containing fixed/updated Levels from 2022-12-22](https://maraakate.org/DK_Update/Download?_id=44912788-6a99-44f2-9b77-32d58640cd81&Type=2)
    * This file is missing in the Linux, FreeBSD and OSX builds and the "SLIM" Windows builds, to keep download file sizes low. You probably want this!
    * extract and put the contained pak6.pak into your `daikatana/data/` dir
* 32-bit textures and unified loadscreens: [pak5.pak](https://dk.toastednet.org/DK13/pak5.zip)
    * Unzip and put the pak5.pak into your `Daikatana/data/` directory.
* A pak9.pak containing most user community maps (excluding some unfinished/unpolished ones): [pak9.zip](https://dk.toastednet.org/Maps/pak9.zip).  [Last Updated 2021-06-02]
    * un7zip and put the pak9.pak into your `Daikatana/data/` directory.
    * [Readme.txt](https://dk.toastednet.org/Maps/dkcustom_readme.txt).

## Soundtrack ##
* [Raw WAV soundtrack](https://dk.toastednet.org/Music/Daikatana_raw_WAV_music.7z).  Normalized to -1db for all tracks.  For use with builds after July 4, 2016 with s_preferred_music_format and s_preferred_music_extension CVAR on OpenAL Windows Builds.  Large file!  Over 800mb!
* [FLAC soundtrack](https://dk.toastednet.org/Music/Daikatana_FLAC_music.zip).  Normalized to -1db for all tracks.  For use with builds after July 4, 2016 with s_preferred_music_format and s_preferred_music_extension CVAR on OpenAL Windows Builds.  Large file!  Over 600mb!
* [OGG soundtrack](https://dk.toastednet.org/Music/Daikatana_OGG_music.zip).  Normalized to -1db for all tracks.  For use with builds after July 4, 2016 with s_preferred_music_format and s_preferred_music_extension CVAR on OpenAL Windows Builds.  Approx. ~300mb.

## Editing Tools ##
* [Map creation tools for Windows from 2020-02-06](https://github.com/maraakate/daikatana/tree/master/assets/dktools_11h.7z)
* [Map compiler, CSV/VSC generator, and PAK generator tools for Linux from 2018-03-30](https://github.com/maraakate/daikatana/tree/master/assets/dktools_11f_test2_linux.tar.bz2)

## Language Packs ##
* [French](https://github.com/maraakate/daikatana/tree/master/assets/DK_English_to_French.zip)
* [German](https://github.com/maraakate/daikatana/tree/master/assets/DK_English_to_German.zip)
* [Italian](https://github.com/maraakate/daikatana/tree/master/assets/DK_English_to_Italian.zip)
* [Spanish](https://github.com/maraakate/daikatana/tree/master/assets/DK_English_to_Spanish.zip)

## Additional Stuff ##
* [Windows Auto-Updater v0.4](https://github.com/maraakate/dk_upd/releases/download/v0.4/dk_upd_v0.4.zip).
* [Windows Auto-Updater Source Code](https://github.com/maraakate/dk_upd/).
* [GameSpy EncType0 Emulator/Master Server Source Code](https://github.com/maraakate/gsmaster).
* [Language DLL SDK](https://github.com/maraakate/dk13_language_sdk).
* [Coop Checkpoints](https://github.com/maraakate/daikatana/tree/master/assets/coop_checkpoints_032817.zip).  If you have better placements or updates to this please open a ticket on the Issue Tracker.
* [Daikatana Server Browser](https://github.com/maraakate/DK_Browser/releases/download/v0.1f-beta/DK_Browser_v01f.zip).  Based on r1ch's Gloom Server Browser source code.  Extract to your Daikatana directory and run DK_Browser.exe.  Source available [here](https://github.com/maraakate/DK_Browser).
* [Winsock v2.2](https://github.com/maraakate/daikatana/tree/master/assets/W95ws2setup.exe).  May be required on unpatched Windows 95 systems.
* [Daikatana JSON Files for Modders](https://github.com/maraakate/dk-csv-to-json).  Daikatana now uses JSON files for AI attributes instead of the old CSV/VSC system.