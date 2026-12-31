<div align="center">

<img src="docs/icon.png" width="96" alt="AudioMixr icon">

# AudioMixr: a lightweight per-app volume mixer for Windows

**Give your game, voice chat and music their own volume, mute and output device.<br>
Just drag each app onto a channel.**

[![Latest version](https://img.shields.io/github/v/release/promptsmithy/AudioMixr?label=version&color=4a7bff)](https://github.com/promptsmithy/AudioMixr/releases/latest)
[![GPL 3 license](https://img.shields.io/badge/license-GPL_3-4a7bff)](LICENSE)
![Windows 10 and 11, 64-bit](https://img.shields.io/badge/runs_on-Windows_10%2F11_(64--bit)-4a7bff)

[**Download AudioMixr.exe**](https://github.com/promptsmithy/AudioMixr/releases/latest/download/AudioMixr.exe) ·
[Get started](#get-started) ·
[Channels](#edit-channels) ·
[Questions](#questions) ·
[Report a problem](https://github.com/promptsmithy/AudioMixr/issues)

<img src="docs/window.png" width="760" alt="AudioMixr, a per-app volume mixer for Windows, with Game, Chat, Media and Aux channels">

</div>

Play your game on your headset and your music on your speakers. Turn down voice chat without
touching the game. Mute a whole channel with a shortcut, even while you play. AudioMixr is free
and open source.

- **Drag and drop:** put an app on a channel, and it plays on that channel's output at that
  channel's volume
- **Your own channels:** start with Game, Chat, Media and Aux, then rename, add or remove
  them, up to eight
- **Shortcuts:** mute a channel from any app
- **It remembers:** open an app again and it goes back to its channel
- **Live sound lines** show which apps are playing
- **Very small:** about 7 MB to download, with nothing to install. On the author's PC it used
  8.4 MB of memory with the window open and 3 MB in the tray
- **Private:** no account, ads or tracking. It only goes online when you press *Check for
  updates* or *Update*

### Is it for you?

| AudioMixr does | It does not have |
|---|---|
| Volume and mute for groups of apps | Equalizer |
| A different output device for each group | Microphone effects |
| Work with any headset or speakers Windows can use | Surround sound |
| Use Windows' own sound settings, with no virtual audio driver | Versions for Mac or Linux |

If you only want the channel mixer of SteelSeries Sonar, AudioMixr is a small alternative.

## Get started

You need 64-bit Windows 10 or 11.

1. **Download** [AudioMixr.exe](https://github.com/promptsmithy/AudioMixr/releases/latest/download/AudioMixr.exe)
   and put it in a folder of your own, not in Program Files.
2. **Open it.** The file isn't signed, so Windows may warn you. If you trust it, choose
   *More info*, then *Run anyway*.
3. **Play something**, then drag the app onto a channel.
4. **Pick an output** for the channel, or leave it on *Windows default*.

> [!TIP]
> Closing the window keeps AudioMixr in the tray, where it goes on moving newly opened apps.
> To quit, right-click its icon there.

## Edit channels

<img src="docs/channels.png" width="560" alt="The Edit channels page, with names, shortcuts and a button to remove each channel">

Press *Edit channels* to rename, add or remove them. Apps on a removed channel go back to Default.

*Set shortcut* gives a channel keys that mute it. None are set at first. AudioMixr asks Windows
for exactly those keys and sees nothing else you type. While it runs, other apps don't get
those keys.

## Questions

<details>
<summary><b>How do I send different apps to different speakers or headphones?</b></summary>

Pick an output for a channel, then drag the app onto it. Everything on that channel plays
there, and AudioMixr remembers it for the next time.
</details>

<details>
<summary><b>An app isn't in the list</b></summary>

Apps appear once they open a sound stream, so start playing something first.
</details>

<details>
<summary><b>An app doesn't move</b></summary>

If the app has its own output setting, set it to "Default" there. Some apps only move
after you restart them.
</details>

<details>
<summary><b>What is Default?</b></summary>

It covers every app that isn't on a channel. Its volume and mute change only those apps,
not the main Windows volume. Its dropdown changes the default output for all of Windows.
</details>

<details>
<summary><b>Why is an app quieter than its channel?</b></summary>

A channel scales the app's own volume. An app at 80% on a channel at 50% plays at 40%.
</details>

<details>
<summary><b>Why do closed apps stay in the list?</b></summary>

They are on a channel, and AudioMixr remembers that. Turn off "Show closed apps" in the
settings to hide them. Their channel is still remembered.
</details>

<details>
<summary><b>Can it get me banned from a game?</b></summary>

AudioMixr doesn't touch games. It uses Windows' own sound settings and ordinary shortcut
keys, so a ban is very unlikely. Nobody can promise that for every anti-cheat, though. If
a game is very strict, quit AudioMixr before you play.
</details>

<details>
<summary><b>How do updates work?</b></summary>

Press "Check for updates" in the settings. Nothing is downloaded until you then press
"Update". "Restart now" switches to the new version. This needs a folder that AudioMixr
can write to.
</details>

<details>
<summary><b>It uses more CPU than I expect</b></summary>

Set "Sound lines" to "Focused" or "Off" in the settings. To find the cause, turn on "Log"
and attach `%APPDATA%\AudioMixr\log.txt` to an
[issue](https://github.com/promptsmithy/AudioMixr/issues). It has no app, device or file
names in it, and AudioMixr never sends it anywhere.
</details>

<details>
<summary><b>How do I remove it?</b></summary>

1. Open the apps that are on a channel and drag them back to Default, with Default at 100%
   and not muted. Windows remembers the output of each app, so this puts them back.
2. Turn off "Start with Windows" in the settings.
3. Quit from the tray icon. Delete the file and the folder `%APPDATA%\AudioMixr`.
</details>

## Good to know

To move apps and change the default output, AudioMixr uses the interfaces behind Windows'
own sound settings. Microsoft does not document them, so a Windows update could break this.

## Help out

Found a problem or have an idea? [Open an issue](https://github.com/promptsmithy/AudioMixr/issues).
To build AudioMixr or change the code, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Copyright (C) 2026 The AudioMixr authors

AudioMixr is free software under the [GNU GPL, version 3](LICENSE). You may use,
change and share it. If you share a changed version, you must share its source code
under the same license and credit AudioMixr by Promptsmithy, as [NOTICE](NOTICE) says.
It comes with no warranty.

The font is [Inter](https://github.com/rsms/inter), under the
[SIL Open Font License](assets/Inter-LICENSE.txt).

AudioMixr is not connected to SteelSeries, Microsoft or any app in the pictures.
