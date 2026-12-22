# <img src="icon.png" width="64" align="center" alt=""> Deep

![Deep](screenshot.png)

**Deep** is a bass shaper for the Mac (Audio Unit) and Windows (VST3): it follows every note of a bass line and gives it
what it lacks: fuller lows, smoother mids, even loudness. A live display shows the note, its twelve harmonics and
the spectrum, before and after; **SUB** lifts weak low notes, **BOOM** holds down the boomy ones, **SMOOTH** takes a hard,
synth-like edge off the mids, and **MATCH** sets the level to the original's. Presets cover bass guitar, warm, deep and
tight basses, troubled recordings, and sung bass too.

## Download

**[Download the latest version](https://github.com/nyfiction/deep-releases/releases/latest)**: one file for the Mac (.pkg) and one for Windows (.zip).
Each includes the Getting Started guide and the licences of the libraries Deep uses.

## Mac (Audio Unit)

**Requirements**: macOS 12 or later, a Mac with Apple Silicon (M1 or later), and a music app that loads Audio Unit
effect plug-ins. Download `Deep-<version>-macOS-AppleSilicon.pkg`.

### Installing

1. Double-click the downloaded file and follow the installer. It is signed with an Apple developer certificate and checked by Apple.
   It asks for your Mac's password because it installs for all users.
2. If your music app was open, quit it completely (Cmd-Q) and open it again.

The Getting Started guide is in **Applications > NY Plug-ins**; the small **?** in the plug-in's window opens it too.

Then load **Deep** as an Audio Unit effect; it is listed under **NY**.

## Windows (VST3)

**Requirements**: Windows 10 or 11, 64-bit (Intel / AMD, or Arm), and a music app that loads VST3 effect plug-ins.
Download `Deep-<version>-Windows.zip`; one installer covers both kinds of PC.

The installer isn't signed with a paid certificate, so Windows SmartScreen may stop it the first time: click
**More info**, then **Run anyway**. It installs Deep into C:\Program Files\Common Files\VST3. If your music app was
open, close it and open it again, then insert **Deep** as an effect; it is listed under **NY**.

## Source code

Deep is open source (MIT licence): its code is in https://github.com/nyfiction/NY, with the libraries it shares with
the other NY audio apps.

## Credits

Deep was created by **Nir Yaniv**. It is built with **MakeASound**, the audio plug-in library by **Eyal Amir**, and
his libraries eacp (the window and its graphics), Miro, EADataStructures, ESIMD and ResEmbed (MIT licence); Apple's
AudioUnitSDK (Apache License 2.0); Steinberg's VST 3 SDK (MIT licence); and NY's own EffectsCore (its sound),
MeterViews (its meters) and PresetViews (its preset list) libraries. Their licence texts
come
with each download. VST is a trademark of Steinberg Media Technologies GmbH.

## Licence and trademarks

Deep is free and open source, under the MIT licence: see [LICENSE](LICENSE). The libraries inside keep their own
licences: see [THIRD-PARTY-LICENCES.txt](THIRD-PARTY-LICENCES.txt).

All product and company names (macOS, Windows, Logic Pro, VST and others) are trademarks of their owners. They are named
only to say what the software works with; NY isn't affiliated with those companies or endorsed by them.
