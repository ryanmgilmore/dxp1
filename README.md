# DXP1

**A six-voice, DX7-compatible FM synthesizer firmware for the Teenage Engineering SP-1.**

DXP1 turns the SP-1 into a sound module: play it over USB MIDI, hear it on the speaker or headphones, or record it on a computer over USB audio. It plays DX7 voice banks, stores four of them on the device, and accepts live edits over SysEx.

> **The banks start empty.** DXP1 ships without any factory sounds: every patch in all four banks is the DX7's plain starting voice, INIT VOICE (a single sine tone). **To hear real sounds, load your own DX7 banks** with the [DXP1 editor](https://ryanmgilmore.github.io/dxp1/dxp1-tool.html) (see [Loading banks](#loading-banks)). Any standard 32-voice DX7 bank `.syx` file works.

DXP1 is human-designed and human-tested, written with AI assistance. The design and the way you play it are the author's, and every feature is tested by a person on a real SP-1.

## Controls

DXP1's controls are all **hold Play, then press a button.**

| To do this | Do this |
|---|---|
| **Power on** | Hold **••** for 1.5 seconds. DXP1 starts **silent**: press **Vol+** to hear it |
| **Power off** | Hold **••** for 5 seconds |
| **Volume** (speaker and headphones) | **Vol+** / **Vol−**, 16 steps. Hold to keep stepping. The volume is remembered |
| **Choose a bank** (1–4) | Hold **Play**, press **Track 1–4**. Each bank comes back on the patch you last played in it |
| **Next / previous patch** (1–32) | Hold **Play**, press **FWD** / **RWD**. Wraps around |
| **See which bank is active** | Hold **Play**: that bank's Track LED blinks. The rest of the time one side LED shows it, with bank 1 at the bottom |
| **Store an edited voice** | Hold **Play**, press **Vol+**. Writes the voice you are hearing over its place in the bank. No undo |
| **Undo unstored edits** | Hold **Play**, press **Vol−**. Goes back to the stored voice; it cannot undo a store |
| **Battery level** | Hold **••** and press **Track 1** |
| **Update the firmware** | Power off, then hold **Track 1 + Track 4** to start the bootloader |

After a patch change the Track LEDs show the patch number for half a second. When a bank or voice is saved, the side LEDs sweep twice; a save waits until no notes are sounding. Faders are not used.

**Over MIDI:** DXP1 listens on **channel 7** (change it in the editor, or choose omni). **CC0** values 0–3 select bank 1–4, and **program change** 0–31 selects patch 1–32.

## Loading banks

The DXP1 editor is a single web page. **[Open it here](https://ryanmgilmore.github.io/dxp1/dxp1-tool.html)**, or download `dxp1-tool.html` from the release and open the file. It needs **Chrome or Edge** (other browsers have no Web MIDI) and nothing else: connect the SP-1 by USB, power it on, and click **Connect**.

1. On the SP-1, **choose the bank you want to fill** (hold Play, press Track 1–4).
2. In the editor, drop a DX7 bank `.syx` file on **Send a bank or voice** and click **Send bank to SP-1**.
3. The editor reads the bank back and checks all 32 voices; the SP-1 saves it to flash and its side LEDs sweep twice.

Repeat for each bank you want. Banks stay on the SP-1 through power-off and firmware updates. The editor can also **read a bank** and save it as `.syx`, set the **receive channel**, **store** the voice you are hearing, and set the **USB audio level**.

Where to find banks: DX7 banks are widely shared online as `.syx` files. Dexed, the desktop DX7 emulator, comes with free banks of its own.

## Installing

> ⚠️ **Flashing any custom firmware, DXP1 included, means you can no longer use Teenage Engineering's stock SP-1 firmware: there is no way to reflash it.** Only continue if you are happy to leave the stock firmware behind for good.

1. Download `dxp1-1.0.bin` from the [latest release](https://github.com/ryanmgilmore/dxp1/releases/latest), and check it against `dxp1-1.0.bin.sha256` if you like.
2. Flash it with the [Solderless](https://solderless.engineering) flashing tool. To start the bootloader, power the SP-1 off (hold •• for 5 seconds), then hold **Track 1 + Track 4**.
3. Power on with a 1.5-second hold on **••**, then press **Vol+**: the SP-1 starts silent.
4. [Load your banks](#loading-banks).

**Updating from a DXP1 beta:** 1.0 stores banks in a new place, so the beta's banks do not carry over. **Before you update, read each bank with the editor and save it as `.syx`**, then send them back after the update.

## Switching to and from feldd

Reflashing between DXP1 and [feldd](https://github.com/ryanmgilmore/feldd-sp1-firmware/releases/tag/v0.32.0r) (the author's fork of feldd, latest release **0.32.0r**) does not erase either one's data. **Flashing feldd keeps your DXP1 banks, and flashing DXP1 keeps your feldd profiles and labels**, ready for when you flash back.

To reach the bootloader from DXP1, power off and hold **Track 1 + Track 4**; from feldd 0.32.0r, hold **•• + Track 1 + Track 4** for about a second.

## What it does

- **Six voices.** A seventh note takes over the oldest, with a short fade instead of a click.
- **DX7 sound engine:** msfa, the engine inside Dexed, adapted for the SP-1's processor. All 32 algorithms, feedback, LFO, pitch envelope and keyboard scaling.
- **USB MIDI in:** notes, velocity, pitch bend, sustain, program change and bank select.
- **DX7 SysEx:** voice and bank dumps in, parameter changes applied to notes that are already sounding, and voice and bank dump requests answered, as a DX7 does.
- **Four banks of 32 voices** saved on the device.
- **Audio out:** the speaker and headphones, and **48 kHz stereo USB audio** to a computer. The USB level is set in the editor and starts at −6 dB, leaving room for loud chords; the volume buttons change only the speaker and headphones.
- **MIDI out on the TRS jack:** whatever arrives over USB is passed through.

## Good to know

- The SP-1 has **no MIDI input on the TRS jack**: DXP1 is played over USB.
- **Very dense patches** played as full six-note chords can push the processor to its limit. DXP1 then drops a few milliseconds of audio instead of crashing.
- A **voice dump, bank dump or program change** stops every sounding note, as desktop Dexed does.
- Some DAWs echo SysEx back to the device. If reading a bank fails, quit the DAW and try again.
- Tested on macOS.

## Licence and credits

DXP1 is © 2026 Ryan Gilmore, licensed under the Apache License 2.0 (`LICENSE`). Its FM engine is msfa from [Dexed](https://github.com/asb2m10/dexed) (Google, Pascal Gauthier and Jean Pierre Cimalando; Apache-2.0). It builds on [feldd](https://github.com/bnjreece/feldd-sp1-firmware) by Benjamin Reece and the [SP-1 tape looper](https://github.com/chattock/sp1-tape-looper) by chattock (both MIT), and runs on Zephyr RTOS. Every component and its licence is in `NOTICE`; the full licence texts are in `THIRD-PARTY-LICENSES.txt`.

DXP1 is an independent project, not affiliated with Teenage Engineering or Yamaha. DX7 is a trademark of Yamaha Corporation, used here only to describe compatibility.

The firmware is released as a binary; the source is not published at this time.
