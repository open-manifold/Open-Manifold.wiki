If you're having a problem with Open Manifold, you can report it to the [issues page](https://github.com/open-manifold/Open-Manifold/issues).

Before creating a new issue, first check [Common Issues](#common-issues) below and see if your problem is there. If it isn't, make sure to check whether or not your problem has already been reported before filing a new issue.

# Bug Report Requirements

A bug report should contain all of the following:

- Operating system or platform (Windows, MacOS, Linux, etc.)
- Version number of Open Manifold. You can find this on the bottom-left corner of the title screen or in the log file (see below).
- A precise description of the problem in the title (e.g. "Game crashes with BPM values > 255", and not "Game is bugged")
- Specific reproduction steps, if applicable. (e.g. "Step 1: enable X, Step 2: do Y, Step 3: observe Z")
- If a custom level is involved in the bug, the level data in question should be included as well.

Note that this applies to _bug reports_; feature requests (e.g. "Add toggle for ABC") and other issues do not have these requirements.

# Logs

When reporting a bug, it's a good idea to include a log file to more closely pinpoint what went wrong. Open Manifold can write a log file when ran with the command line argument `-l`:

```
> OpenManifold.exe -l

> type log.txt
OPEN MANIFOLD v0.0.0
Build Date: Mar 16 20XX at 10:10:10
========================================
Initializing...
Loading configuration...
Creating window with resolution 1280 x 720...
...
```

Depending on the exact issue, adding the `-d` argument may help, as doing so adds additional information to the log:

```
> OpenManifold.exe -l -d

> type log.txt
OPEN MANIFOLD v0.0.0
Build Date: Mar 16 20XX at 10:10:10
========================================
Initializing...
Loading configuration...
[!] Enabling debug features. These are intentionally undocumented and may have odd behavior!
Creating window with resolution 1280 x 720...
...
```

# Common Issues

## The game crashes immediately on startup / doesn't open

This usually happens when files are either missing or not in the expected location, most commonly the SDL2 runtime binaries (the .DLL files for Windows users). Make sure that all the following files are in the same location as the game's executable:

* SDL2.dll
* SDL2_image.dll
  * libpng16-16.dll
  * zlib1.dll
* SDL2_mixer.dll
  * libogg-0.dll
  * libvorbis-0.dll
  * libvorbisfile-3.dll
* libwinpthread-1.dll

Another common cause of this is a malformed configuration file. Try deleting (or renaming) `config.json` and then launch the game; Open Manifold will generate a new config file on startup.

## The game crashes when trying to select a certain level

This usually means the [level.json](level.json) file is malformed, most likely the result of either missing commas/brackets, extra commas, or incorrect values for a parameter. The game will attempt to check for any errors in level.json and throw up an error screen if it finds any issues (printing said issue to the log), but Open Manifold is known to be quite picky, so ensure your JSON is properly formatted. You can use a JSON linter such as [this one](https://jsonlint.com/) to check for errors.