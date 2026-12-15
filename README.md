<h1 align="center">Eastwest Symphonic Choirs - Sampled Choir Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-23a5d5?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Eastwest Symphonic Choirs - choir sample library, word builder, phrase banks, film scoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Eastwest Symphonic Choirs on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Quick Setup for Windows</h2>

<p align="center">
  <a href="https://tree-fox-stone.github.io/eastwest-symphonic-choirs/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added WordBuilder 3 with per-syllable velocity, pitch, and vibrato curve editing and MIDI drag-out to the host piano roll.
* Fixed a note-off dropout in the Phrase Editor that cut the final consonant of Latin and Slavic phrases below 60 BPM.
* Improved streaming on sustained vowel layers, cutting disk reads by roughly 40 percent on Spinach or Vorb sample sets.
* Removed the legacy 32-bit VST2 installer and the old license key dialog, replaced by the unified activation agent.
* Updated the bundled Play engine to 8.2.4 with preset loading and offline RAM usage fixes for large multis.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.1 | 2026-02-18 | WordBuilder 3, MIDI drag-out, VST2 cleanup |
| 2025.4 | 2025-11-06 | Phrase bank search, consonant timing fix, CPU tuning |
| 2025.3 | 2025-08-22 | 48 kHz alternate layer, preset manager rewrite |
| 2025.2 | 2025-05-14 | Play engine 8.2 update, bank corruption fix |
| 2025.1 | 2025-02-03 | New Slavic bank, reverb impulse set, activation fixes |

## Core features
​
* Ships sampled SATB choirs with vowel, legato, and consonant articulations in multiple dynamic layers.
* WordBuilder spells phonemes from typed or imported text and maps them across the choir sections.
* Phrase banks cover Latin, English, German, Slavic, and Italian with pre-timed syllable sequences.
* KONTAKT and VST3/AU plugin formats load alongside the bundled Play engine.
* Multi-language phrase editing with syllable timing, pitch curves, and dynamic shaping per part.
* Consonant release samples, vibrato control, and ensemble size adjustment per section.
* Disk streaming from Vorb and NCW compressed sample sets with purge and RAM load options.
* Integration with DAW tempo maps for phrase sync and phrase bank search by language or syllable.

## Migration from previous versions

Version 2026.1 changes the sample library layout: the older single-library folder is replaced by per-bank folders under the new Bank Index, and old phrase files in the legacy .ewq format need conversion. WordBuilder 2 settings, including custom phoneme maps and phrase timing presets, are imported into WordBuilder 3 on first launch but are stored in a different location. The 32-bit VST2 plugin and the old license key dialog are gone; any host session still referencing them must be re-pointed to the 64-bit VST3 or AU plugin.

Before upgrading, back up your WordBuilder 2 presets and any custom phrase banks, then close all hosts. Run the 2026.1 installer, let it relocate the sample folders, and on first launch accept the preset import prompt. Reauthorize through the activation agent, then reopen each project and confirm the plugin is the 64-bit version. Keep the previous installer available until sessions are confirmed working.

## FAQ

### How does WordBuilder handle text that is not in the phrase banks?

WordBuilder parses typed text into phonemes and matches them against the phoneme table, then maps durations per syllable. You can adjust individual phoneme timing, velocity, and pitch after the initial parse.

### Can I load choir sections separately, or only as a full ensemble?

You can load SATB as a full ensemble or as individual sections, and each section can have its own WordBuilder instance. Section and ensemble presets are separate items in the preset manager.

### What sample formats does the library use?

The library ships in Vorb and NCW compressed sample sets, with an optional uncompressed install for lower streaming load. Both formats work with the bundled engine and with KONTAKT.

### Does WordBuilder sync to the DAW tempo map?

Yes. Phrase timing follows the host tempo map when sync is enabled, and phrase starts can be aligned to the grid. MIDI drag-out lets you place timing directly in the host.

## Notes

Eastwest Symphonic Choirs is a trademark of East West Sound. KONTAKT is a trademark of Native Instruments. Sample content, installer, and activation terms are set by the vendor and may change between releases.

<!-- m:5c7c39b8d9 -->
