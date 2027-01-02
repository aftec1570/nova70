# Nova70

**My PCM 70 started to act up. So I made a 1:1 emulation while it still works.**

Nova70 is a free plugin model of the PCM 70 digital effects processor (1985), firmware V2.0. It is not a
reverb "inspired by" the PCM 70: it is one particular unit – mine – rebuilt from its firmware, its schematics and
measurements, with its flaws and its drifts left in. Every one of them is a switch, so you can also have the
idealised PCM 70.

![Nova70: the faceplate, and the strip with presets, FX Editor and the unit model](images/panel_pro_121.jpg)

**[Download Nova70 1.2.15](https://github.com/aftec1570/nova70/releases/latest)** · free, also for commercial audio work ·
macOS (Apple silicon and Intel, macOS 11+) and Windows (x64) · [hillsidestudio.io](https://hillsidestudio.io/software/nova70/) ·
[Support on Ko-fi](https://ko-fi.com/hillsidestudio)

---

## Light on your CPU and memory

An emulation this deep does not have to be heavy. The engine is native code; no ROMs run at play time.

| | |
|---|---|
| **≈ 4 % of one core** | per instance at 48 kHz on a MacBook (Apple silicon): roughly **25 instances per core**. Every program costs the same, within 0.05 percentage points. |
| **0.88 MB** | of memory per instance at 48 kHz (1.07 MB at 192 kHz). 100 instances fit in one process in about 140 MB. |
| **0 allocations** | on the audio thread, checked by tests: no surprise spikes. |
| **Light editor** | redraws only when something changes: about 0.2–0.4 % of a core while open and idle. |

## How deep it goes

The PCM 70 is a small computer with analog circuits around it. Both were emulated.

- **The computer, closely enough for the unit's own program ROMs to boot on it.** Two Z80s, the signal processor
  (128 microinstructions per sample, 18-bit arithmetic, 32K delay reach) and the memory, on one timeline from one
  13.000 MHz crystal: 33 854.17 Hz, confirmed on the unit to about 10 ppm.
- **The analog path, measured on the unit.** Input gain stages and the 9-pole low-pass, the 16-bit converters, the
  output filter, shelf and VCA, and the dry path with its own VCA.
- **A reference to check against.** In the lab, the unit's original V2.0 firmware runs unmodified on the emulated
  hardware. That reference is internal; Nova70 itself contains no ROM images. The plugin's native engine was
  checked against it call by call and sample by sample.

### Nerdy details I found, and kept

| | |
|---|---|
| **−15.99 ppm** | My crystal runs slow: 0.03 cent of pitch. Inaudible. It is in there anyway. |
| **8 dB down at 14 kHz** | The specification allows 1 dB. A high-frequency cut that is on no schematic. |
| **The leak** | At 100 % wet, input still reaches the outputs, about 33 dB below the first echo. |
| **One DAC, both ways** | The same 16-bit chip converts out and sits in the A/D loop. One bit weight is 0.7 LSB off. |
| **32K, not 64K** | Program 2.0 plays its chords correctly only when the top address bit is ignored. |
| **11 dB over full scale** | 1 kHz drops 12.63 dB on the unit, 12.51 dB in the emulation. |

**SUPER NERDY STUFF – every flaw is a switch.** Converter noise in three idle states, the right channel's
8 microsecond lag, the clock offset, the warm-up drift, the leak: switch them off one at a time and hear what each
one does. All off, it is the idealised unit; all on, it is mine.

<img src="images/nerdy_panel_112.jpg" alt="The SUPER NERDY STUFF panel" width="440">

## What was compared with what

**My PCM 70** (recorded with test signals) → **the reference** (original firmware on two emulated Z80s) →
**Nova70** (the plugin you load).

- **−54.9 dB null against my unit** on program 1.2, 1 to 4 kHz. The unit against a second recording of itself:
  −52.2 dB. Level within 0.5 dB from 100 Hz to 14 kHz on four programs. Phase coherent with the unit: the wet path
  within 10 microseconds up to 13 kHz, a fraction of a sample.
- **0 mismatches** in 327 892 handler, 997 034 modulation and 1 065 202 detector calls. 0 differing samples in 66
  V2.0 and 81 V3 test cases. On its own timing, 42 of 43 V2.0 and 41 of 42 V3 programs stay inside the reference's
  own run-to-run spread.
- **The one exception.** The modulation depends on which cycle the processor happens to be in, so it cannot be
  reproduced bit for bit every time, not even by the unit itself. The algorithm, the frequency response, the decay
  and everything else can.

Nova70 is built from the PCM 70 itself: the original V2.0 firmware ran on emulated hardware to make a bit-exact
reference, the analog path was measured on a real unit, and the plugin's engine was verified against that reference
call by call and sample by sample. *We believe Nova70 is the most thoroughly verified PCM 70 emulation available.*

**Honest limits.** That last sentence is our opinion; no other emulation was measured. Bit-exact means against the
reference, not the hardware, which was compared at audio level. MIDI is not emulated. Two programs miss the audible
rule on one decay-time row each: 0.6 of V2.0 and 0.3 of V3.

## What is in it

- All 43 V2.0 factory programs and the 42 V3 programs (as a second tree), the parameter pages, 50 registers, the soft
  knob, MIX and BYPASS, the 16-character display and the headroom LEDs.
- The faceplate editor with HILLSIDE MIX MOD, a 100% WET key and a MIX LOCK key (keeps your wet/dry setting when
  you change programs); a strip with presets, SAVE AS / DELETE, the FX Editor
  (every parameter of the running program in one list) and SUPER NERDY STUFF. Resizable from 60 % to 250 %; the last size is remembered.
- Stereo in / stereo out, mono in / stereo out, and mono in / mono out (folded, with a warning). Like the unit, Nova70 has one input: a stereo input is summed to mono, (L+R)/2, the dry signal too. To keep a stereo source in stereo, use it on a send or bus at 100 % wet.

| | |
|---|---|
| ![FX Editor](images/fx_editor_overview.jpg) | ![Preset list](images/preset_list_logo.jpg) |

## Download and install

Get the files from **[Releases](https://github.com/aftec1570/nova70/releases/latest)**.

| System | File | Formats |
|---|---|---|
| macOS 11 or later, Apple silicon or Intel | `Nova70-1.2.15-macOS-AAX-VST3-CLAP-AU.dmg` (signed and notarized) | VST3, Audio Unit, CLAP, AAX (Pro Tools) |
| Windows 10 or 11, x64 | `Nova70-1.2.15-Windows-x64.zip` | VST3, CLAP |
| macOS 10.15 (Intel), **unsupported** | `Nova70-legacy-1.2.15-macOS-10.15-VST3-CLAP-AU.zip` (manual install, not tested by us) | VST3, CLAP, Audio Unit |

- **macOS:** open the DMG, run *Install Nova70.pkg*, accept the licence, choose the formats, then rescan in your host.
- **Windows:** unzip, run the Setup, accept the licence, choose the formats, then rescan. The installer is not
  code-signed: if Windows shows "Windows protected your PC", click *More info*, then *Run anyway*.
- The user manual (PDF) is in both downloads. Hosts list Nova70 under the maker *Hillside Studio*.

![Nova70 on Windows](images/win_power_up.png)

## Licence

Free, **also for paid and commercial audio work**: recording, mixing, mastering, sound design, broadcast, and
releases that are sold. The audio you make with Nova70 is yours. What is not allowed: selling Nova70, sharing the
installer (link to this page or to hillsidestudio.io instead), and using any part of Nova70 (its code, design or
content) in a commercial product without prior written permission: ask at info@hillsidestudio.io. Full text: [LICENSE.txt](LICENSE.txt).

## What's new in 1.2.15

- The labels on the panel are sharp, in Pro and Go mode. On normal (not Retina or high-DPI) screens they used to look blurred. At small sizes the small labels are also larger, where there is room.
- If you have never chosen a window size, Nova70 now opens at 125 or 150 % on a normal screen that is wide enough, also in sessions you made earlier. A size you have chosen is kept.
- Audio Unit: an .aupreset file saved by the host now keeps its name, and when one is loaded the plugin tells the host which preset it is. Before, this could keep the host from stepping to the next or previous preset.
- The sound does not change.

## What's new in 1.2.14

- VST3: Nova70 no longer uses 100 % of a CPU core in WaveLab Pro 13 when it is only loaded. The plugin and the host kept restarting each other; Nova70 now tells the host about its settings only when something really changed.
- The sound does not change. There is no version 1.2.13.

## What's new in 1.2.12

- New switch in SUPER NERDY STUFF, under PANEL: "Number keys load the program at once". Off by default: the keys work as on the unit, a number key selects a program and LOAD loads it. Switched on, a number key loads the program it selects.

## What's new in 1.2.11

- VST3 and AAX: the host now reads Nova70's real settings from the start. Until now it could show the settings of HILLSIDE70 on a new instance that was running FACTORY SPEC; in Pro Tools the values are now right after a session or a preset is loaded too.
- A program chosen by the host while Nova70 is deactivated is now loaded when it is activated again. A session saved with the display and the sound on different programs now loads the program it shows.

## What's new in 1.2.10

- Sleep in silence: with nothing coming in and nothing audible going out, Nova70 stops working until sound or a control wakes it. Asleep it uses 0.02 to 0.03 % of one core instead of about 3 % (MacBook with Apple silicon, 48 kHz). On in new instances, off in saved sessions.
- FACTORY SPEC now also uses the nominal 0.4 dB a step of the effect level control. Sessions saved with 1.2.9 keep their sound.

## What's new in 1.2.9

- New instances sound brighter: they start as a unit that meets the published specification (FACTORY SPEC, flat within 1 dB up to 15 kHz) instead of the one measured unit, which is about 9 dB down at 14 kHz.
- The measured unit is one click away as HILLSIDE70 in SUPER NERDY STUFF; press START next to it to start new instances with it. The two setups replace DEFAULT and HILLSIDE NOVA70.
- Saved sessions keep their sound, and a start setup you had already chosen stays.

## What's new in 1.2.8

- The host can now bypass Nova70 in the VST3, Audio Unit and CLAP versions too, for example with Cubase's own bypass button. You hear the track's own stereo input, in time with the rest. Before, only the AAX version had a host bypass.

## What's new in 1.2.7

- The UP and DOWN keys on the faceplate now work as on the unit: DOWN goes to the next row, UP to the previous one. Before, the two were swapped.
- Long and infinite reverbs are no longer cut off by hosts that put a plugin to sleep when its input is silent. In the VST3, 4.4 INF REVERB with REV TIME at INF could stop after a few seconds.

## What's new in 1.2.6

- **Fixed:** Pro Tools' insert Bypass now works. Before, bypassing Nova70 from Pro Tools did nothing and the reverb stayed on (only the BYP key worked). Now the host bypass passes the dry input, kept in time with Nova70's latency, with a short crossfade.
- **Improved:** in Go mode, while you turn Size or Length, the knob's window shows the value it will have (for example the room size) instead of the number of clicks waiting ("+4").

## What's new in 1.2.5

- **Fixed:** a preset or program change now takes effect even when the host is not processing audio. Before, on a stopped track with no audio running through it (REAPER shows "0/0 spls"), only the preset name changed and the unit stayed on the old program until audio ran again.

## What's new in 1.2.4

- **Host tempo.** *Tempo sync*: the BPM programs (0.8, 0.9, 1.7, 1.8, 2.4, 2.5) follow the session tempo as their RATE. *Tempo delays*: in the delay programs (for example 1.3 CIRCULAR DLYS) each voice's delay snaps to a beat grid at the session tempo (1/24 to 1/2 beat), keeping the program's rhythmic shape. Both are automatable plugin parameters (29-31), saved with the project, not in presets.
- **Go mode** has the tempo controls too: tempo readout, SYNC and TMPO DLY keys and the grid window. The FX Editor has a HOST TEMPO group.
- The new-version notice moved to the blue field under the display and blinks.

## What's new in 1.2.3

- **Fixed:** the red 0 dB HEADROOM LED now stays lit while the input clips, like the other LEDs (before, it only flashed).
- **Fixed:** with Converter non-linearity off, a negative input overload now clips instead of crackling (the default setting was not affected).
- **Manual:** the mono input is explained better: a stereo input is summed to mono, the dry signal too; use a send or bus at 100 % wet to keep a stereo source in stereo.

## What's new in 1.2.2

- A **START** key on every row of the SETUPS list (SUPER NERDY STUFF) chooses the setup that new Nova70 instances start with. Its LED shows the choice; it is shared by all instances and does not change the instance you are working in. Saved projects and presets load as before.

## What's new in 1.2.1

- **TRAY key: close the strip.** A new key on the faceplate, under the HEADROOM LEDs, closes and opens the strip below the faceplate; closed, Nova70 is the faceplate alone. The choice is remembered for new instances. When the strip is closed and an update is out, the TRAY LED blinks amber.
- **The strip lines up with the faceplate** (thanks to suggestions from the forum): OUTPUT sits under the Mix knob, GO / PRO next to it, the keys under the display and the soft knob.
- **Fixed:** in Go mode, "Show in FX Editor" could open the next entry instead of the knob's own (for example on 3.0, Diffusion opened Attack).
- **Hosts list Nova70 under the maker "Hillside Studio"** (was hillsidestudio.io). Existing projects load as before; a host may need a rescan.
- **macOS 10.15:** the Audio Unit no longer needs macOS 11 functions to load. macOS 11 stays the minimum; for 10.15 there is an unsupported archive for manual install.

![Nova70 with the strip closed (TRAY)](images/tray_closed_121.jpg)

## What's new in 1.2.0

- **The Go knobs can be automated.** The eight Go knobs are host parameters 21 to 28, named after the knobs of the running program (for example "Go 2 Size"); the names change with the program. They work in Go and Pro mode, and Go knob moves in the editor can be recorded as automation. Projects and presets saved with earlier versions load as before.

## What's new in 1.1.5

- **The editor keeps its own size in every host.** A large host window or FX chain pane no longer makes Nova70 grow; only its own size menu and corner grip change the size.

## What's new in 1.1.4

- **Go mode:** no frame around the selected knob any more; the arrow keys and Tab still work on it.
- **macOS installer:** the licence and the last page are readable in light mode.

## What's new in 1.1.3

- **Windows: no more freeze when closing a project.** REAPER could hang at "Unloading" when a project was closed, or Nova70 was removed from a track, after the Nova70 window had been opened.
- **The Hillside logo on the faceplate**, above "hillsidestudio.io"; a click on it opens the website.

## What's new in 1.1.2

- **The version is shown on the faceplate**, under "hillsidestudio.io", so you can see which version is installed.

## What's new in 1.1.1

- **The editor size is remembered**: pick a size from the size menu, drag the corner grip or the host's window edge,
  and the next Nova70 you insert opens at that size, in any project. On Windows it is kept as a percentage, so it
  stays right at any display scaling.

## What's new in 1.1.0

- **Go mode**: two keys on the strip, GO and PRO, choose how the strip looks. Pro is the strip you know. Go replaces
  FX EDITOR, SUPER NERDY STUFF and DELETE with **eight quick knobs** for the running program (for a reverb: Decay,
  Size, Pre-delay, Diffusion and so on), each with a window showing the unit's own value. A knob does what the FX
  Editor does for the same entry, so the program shows EDITED and STORE or SAVE AS keep the change. The choice is
  remembered for every instance and session.
- **Intel Macs and macOS 11+**: Nova70 is now a universal build (Apple silicon and Intel) and runs on macOS 11 or later.

![Go mode: the strip with eight quick knobs for a reverb program](images/panel_go_logo.png)

## What's new in 1.0.1

- **MIX LOCK**: a key next to 100% WET. When it is on, loading a program, preset or register keeps your wet/dry
  setting instead of the program's own MIX.
- **Larger, sharper text** on the bottom strip (SAVE AS, FX EDITOR, status line), also on Windows with display scaling.
- **Update notice**: when a newer version is out, the strip shows a link to the download page. Nova70 asks GitHub at
  most once a day; only the plugin version (in the User-Agent) and your IP address reach GitHub. Turn it off with
  *Check for updates* in the SUPER NERDY STUFF panel.

Full notes: [Releases](https://github.com/aftec1570/nova70/releases/latest).

## Feedback

Bug reports and impressions are welcome: open an issue here or write to info@hillsidestudio.io.

## Support

Nova70 is free. If it earns a place in your rack, you can buy me a coffee on
**[Ko-fi](https://ko-fi.com/hillsidestudio)**. It keeps the free plugins coming.

---

Zoltán Szakály · Hillside Studio · *Innovation Over Imitation* · [hillsidestudio.io](https://hillsidestudio.io)

<sub>PCM 70 is a trademark of its owner and is used here only to describe the hardware that was
emulated. Nova70 is an independent project and is not affiliated with, endorsed by or sponsored by the trademark
owner. All figures are from the project's own test and measurement records.</sub>
