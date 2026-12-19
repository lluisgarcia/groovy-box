# Groovy Box

![Groovy Box screenshot](groovy-box.webp)

A groovebox you can play in your browser or load as a VST3 plugin or standalone app. Ten-track step sequencer, 16 drum kits, bass and pad engines, three sound labs, a master effects rack, and a compressor and EQ on every bus.

Free to use, including for music you sell. Version 1.0.0.

## What it does

- **Step sequencer:** 10 tracks (Kick, Snare, Hi-Hat, Open Hat, Clap, Bass, Root, 3rd, 5th, 7th), 8 / 16 / 32 / 64 steps, drag to paint steps.
- **Sounds:** 16 drum kits, 8 bass sounds, 7 pad sounds; key and scale (minor / major) that retune every synth track.
- **Sound Labs:** Kick Lab, Bass Lab and Pad Lab, each with a quick Shaper and a full Advanced Synth, with 23, 21 and 23 presets.
- **Master effects:** DJ filter, lo-fi crush, tape saturation, flanger, delay and reverb.
- **Mixing:** compressor and 5-band EQ on 7 buses (master, kick, snare, hi-hats, clap, bass, synth), with presets.
- **Performance:** 7 pattern banks (A-G), 20 drum beats, FILL and DROP, group mutes, loop quantize, half-time / double-time feel, groove presets.
- **12 visual themes.**
- **Save and export:** projects as `.json`, MIDI and WAV export (including single-track stems).
- **Plugin and standalone:** the VST3 loads as an instrument, follows the DAW's tempo and play/stop, takes MIDI input, and every control can be automated.

The full reference is in the user manual PDF inside each download.

## Downloads

Get the latest version from the **[Releases page](https://github.com/lluisgarcia/groovy-box/releases)**:

- `GroovyBox-1.0.0-Windows-VST3.zip` - the VST3 plugin
- `GroovyBox-1.0.0-Windows-Standalone.zip` - the standalone app
- `SHA256SUMS.txt` - checksums for both zips

Or play it right now in the browser, with nothing to install: <https://www.lluisgarcia.es/lab.html#music>

Official downloads are only https://www.lluisgarcia.es and the Releases page of this repository.

## Install (Windows)

**VST3:** unzip, copy the whole `Groovy Box.vst3` folder to `C:\Program Files\Common Files\VST3`, then rescan plugins in your DAW.

**Standalone:** unzip and run `Groovy Box.exe`. No installation needed.

## Requirements

Windows 10 or 11, 64-bit. The interface uses Microsoft WebView2, which comes with Windows 10 and 11. The browser version runs in a current Chrome, Edge or Firefox.

## Not signed

The Windows files are not code-signed, so Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**. Files from the official downloads are safe.

To check a download, compare its SHA-256 with `SHA256SUMS.txt`:

```
certutil -hashfile "GroovyBox-1.0.0-Windows-VST3.zip" SHA256
```

## Licence

- Free to use on as many of your own computers as you like, for any purpose, including commercial music. What you make with it is yours, and no credit is required.
- You may not sell, rent or bundle it, re-upload or mirror it elsewhere, or modify or reverse engineer it.
- Share the link to the official page instead of the files.

This is freeware, not open source. The full terms are in [LICENSE.txt](LICENSE.txt). Licences of the open-source components inside Groovy Box are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

VST is a trademark of Steinberg Media Technologies GmbH.

---

Designed by Lluís García, built with the help of AI tools.
