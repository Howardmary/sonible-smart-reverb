<h1 align="center">Sonible Smart Reverb - AI Reverb Plugin on Windows 10/11</h1>

<p align="center"><i>Sonible Smart Reverb is a reverb plugin for VST3, VST2, and AAX host applications on Windows. It uses content-aware profile matching to build a reverb space that suits the material you feed it, and it is used by mixing engineers, producers, and post-production editors.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Sonible Smart Reverb on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://howardmary.github.io/sonible-smart-reverb/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Sonible Smart Reverb

Sonible Smart Reverb is an audio reverb plugin from the Austrian developer Sonible, built around a learning engine that listens to the incoming signal and suggests a reverb character that matches it. Where most reverbs ask you to dial in decay, pre-delay, and tone from scratch, Smart Reverb starts from a profile chosen for the source and then lets you shape it. Its distinguishing feature is frequency-selective reverb shaping: you can decide which parts of the spectrum receive more or less reverb rather than treating the whole signal the same way.

The plugin was designed for mixing and post-production sessions running inside a DAW, so it loads as an insert on vocals, drums, guitars, dialogue, or ambience buses rather than running as a standalone application. On Windows it works as a plugin inside any VST3, VST2, or AAX compatible host, which puts it alongside your existing EQ, compression, and metering tools in the same channel strip. Sessions that already rely on a standard reverb send and return setup can swap Smart Reverb onto the return without reorganizing the rest of the mix.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or equivalent AMD | Intel Core i7 or equivalent AMD |
| RAM | 8 GB | 16 GB or more |
| GPU or network | No dedicated GPU required; internet for activation | Internet connection for license activation and updates |
| Storage | 500 MB free for plugin and presets | 1 GB free on an SSD |
| Host | VST3 or AAX compatible 64-bit DAW | Latest VST3 hosting DAW with sidechain support |

## What It Does

* Analyzes the incoming audio signal and proposes a reverb profile matched to its character.
* Shapes reverb amount separately across frequency bands so low end and high end can be treated differently.
* Adjusts stereo width of the reverb return independently of the dry signal.
* Applies reverb with a profile-driven approach that responds to the specific material on the track.
* Stores and recalls presets so a reverb setting can be reused across songs and sessions.
* Runs as an insert or send effect inside a compatible host on Windows 10 and 11.

## Why It's Useful

Reverb is one of the slowest things to get right in a mix. You know the vocal needs space, but finding the decay time, the pre-delay, and the tone that make it sit without washing out the words can eat twenty minutes. Smart Reverb shortens that loop by analyzing the signal first and giving you a starting point that already fits the source, so you spend your time making small adjustments instead of hunting for a preset that half works.

Frequency-selective shaping solves a problem that ordinary reverbs create. When you send a full-range vocal into a reverb, the low frequencies build up and the reverb turns muddy, and the usual fix is to EQ the return and hope the balance holds. With per-band control you can keep the body of the reverb away from the low mids and let the airy top ring out, which keeps the mix clear without extra processing.

Post-production work benefits from the same idea. Dialogue needs to sound like it belongs in a room, but a reverb that blooms too much makes speech harder to follow. Being able to tune the reverb response by frequency and width means you can place a voice in a space while keeping intelligibility intact, and the preset library lets you carry a room character from one scene to the next.

## Getting Started

1. Run the Smart Reverb installer and let it place the plugin in your VST3, VST2, and AAX folders, then restart your DAW so it rescans.
2. Open your DAW, add Smart Reverb as an insert on a vocal or instrument track, and play a few seconds of audio so the engine can hear the signal.
3. Press the profile or learn control in the plugin window and let Smart Reverb analyze the track, then pick the suggested profile that matches the source.
4. Set the dry and wet balance with the mix control, starting around 20 to 30 percent on an insert.
5. Adjust the frequency-selective curve to pull reverb out of the low mids, and set stereo width to taste.
6. Save the result as a preset so you can recall the same space on other tracks or in later sessions.

## Common Tasks

**Add space to a dry vocal.** Insert Smart Reverb on the vocal track, run the profile analysis, and choose the vocal profile from the suggestions. Back the mix down until the words stay upfront, then trim the low-mid band on the frequency curve so the reverb does not crowd the singer.

**Match reverb across a set of tracks.** Set up Smart Reverb on a reverb return, send several instruments to it, and save the setting as a preset. Load that preset on other sends so every element shares the same room character instead of each track having its own unrelated space.

**Place dialogue in a scene.** Load Smart Reverb on a dialogue bus, run the analysis on a clean line, and pick the speech-oriented profile. Reduce the reverb on the low frequencies to keep the voice intelligible, and widen the stereo control slightly if the scene needs a larger room.

**Tame a reverb that muddies the mix.** Open the frequency-selective display and lower the reverb level in the low-mid range while leaving the high end untouched. Narrow the stereo width if the return is spreading too far across the image.

## FAQ

### Does Smart Reverb need an internet connection to work?

Activation requires a connection the first time, and updates are downloaded online. After the license is activated, the plugin runs offline inside your DAW.

### Can I use Smart Reverb on a reverb send instead of an insert?

Yes. Load it on an auxiliary return, route sends from your tracks to that return, and set the mix to full wet so only the reverb is heard. The same profile and frequency controls apply.

### What does the profile analysis actually listen to?

It listens to the audio arriving at the plugin input and evaluates its spectral and dynamic character. The result is a suggested reverb profile, which you can accept or replace with another profile from the list.

### Does Smart Reverb support sidechain input from another track?

It can use a sidechain signal where your host provides one, which lets the reverb respond to a different source than the one being processed. Check your DAW's routing options for the sidechain menu on the plugin.

## Notes

Sonible Smart Reverb is a commercial plugin developed by Sonible GmbH. Windows, VST, VST3, AAX, and DAW names mentioned here are trademarks of their respective owners. Feature availability and system behavior may differ between plugin versions and host applications.