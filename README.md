# hpSOFAudio — internal microphone array (SOF DMIC) driver for HP Tiger Lake laptops on macOS

> **hpSOFAudio is a fork of [LatSOFAudio](https://github.com/shubhambanekar/LatSOFAudio)**,
> via macintelk's Tiger Lake fork ([macintelk/LatSOFAudio](https://github.com/macintelk/LatSOFAudio)),
> which in turn derives from DexterSLamb's [CmlSOFAudio](https://github.com/DexterSLamb/CmlSOFAudio).
> All credit for the SOF bring-up goes to those projects; this fork adds 4-mic
> DMIC support for HP Tiger Lake laptops.

hpSOFAudio brings up the **4-microphone digital array** of the HP EliteBook x360
1040 G8 under macOS. The kext loads Sound Open Firmware (SOF) on the Intel
audio DSP, configures both PDM controllers and exposes a **4-channel**
CoreAudio input device. AppleHDA keeps the Realtek codec (speakers and
headphones) untouched.

Everything below the line at the end of this section is the upstream README,
kept for its architecture notes and debugging history.

## Tested hardware

| | |
|---|---|
| Machine | HP EliteBook x360 1040 G8 |
| CPU | Intel Core i7-1185G7 (Tiger Lake) |
| Audio DSP | Intel cAVS 2.5, PCI device 0xA0C8 |
| Codec | Realtek ALC285 — driven by AppleHDA/AppleALC, not by this kext |
| macOS | Tahoe 26.x (tested on 26.7.2) |
| Bootloader | OpenCore |

No other machine has been tested.

## Status

**1.0.1 — 4-channel DMIC capture verified on 2026-12-06** (one machine):

- The DSP firmware boots and the topology loads (8 OK, 0 FAIL).
- CoreAudio shows the device as the default input with 4 channels at 48 kHz.
- In a 10 s test recording all four channels carry their own live signal.
  The RMS level of each channel is within about 2 dB of the same
  microphones recorded under Linux SOF on this machine. (The 2-channel
  upstream build was about 13-15 dB lower.)
- The microphone re-arms after sleep/wake.
- Speakers and headphones still work.

What changed from upstream: the DMIC DAI configuration now enables both
PDM controllers (PDM0 + PDM1), capture runs at 4 channels S32 / 48 kHz
(HDA stream format 0x0043), and the CoreAudio engine has 4 input channels.
All values come from this laptop's own Linux SOF IPC traffic.

## Requirements

- OpenCore `Kernel -> Quirks -> DisableIoMapper = true`. With VT-d active,
  the DSP's DMA is dropped without any error (see the upstream notes below).
- Install into **/Library/Extensions** (the Auxiliary Kernel Collection),
  **not** OpenCore `Kernel -> Add`. The kext links against
  `com.apple.iokit.IOAudioFamily`, which on macOS Tahoe exists only in the
  System Kernel Collection. OpenCore injects into the Boot Kernel
  Collection, where that dependency cannot resolve, so OpenCore silently
  drops the kext.
- The SOF firmware `sof-tgl.ri` (not included in this repository), from
  [sof-bin releases](https://github.com/thesofproject/sof-bin/releases),
  placed in `kext/LatSOFAudio/Firmware/`.
- Xcode or the Command Line Tools to build.

## Full audio setup (HP EliteBook x360 1040 G8)

hpSOFAudio drives only the internal DMIC array on the Intel DSP. Speakers and
the headphone jack go through the Realtek ALC285 codec via AppleALC with
layout-id 41 (boot-arg `alcid=41`, or `layout-id` = 41 in DeviceProperties).
Layout 41 is submitted upstream in
[acidanthera/AppleALC#988](https://github.com/acidanthera/AppleALC/pull/988);
until it ships in an AppleALC release, build AppleALC from that PR's branch.

## Build

```bash
cd kext                     # build.sh must run from kext/ (relative .incbin path)
cp /path/to/sof-tgl.ri LatSOFAudio/Firmware/
zsh build.sh                # -> kext/LatSOFAudio.kext
```

Built from tag `v1.0.1-g8` with the firmware used on the test machine,
the kext binary was byte-identical to the verified build
(sha256 `785f83f68b335b1f9df8eb931dbe1063ef6a72f594675d54158e68b7c46ad80c`).
A different `sof-tgl.ri` gives a different hash.

## Install

Back up any installed copy first, then:

```bash
sudo rm -rf /Library/Extensions/LatSOFAudio.kext
sudo ditto kext/LatSOFAudio.kext /Library/Extensions/LatSOFAudio.kext
sudo chown -R root:wheel /Library/Extensions/LatSOFAudio.kext
sudo find /Library/Extensions/LatSOFAudio.kext -type d -exec chmod 0755 {} +
sudo find /Library/Extensions/LatSOFAudio.kext -type f -exec chmod 0644 {} +
sudo chmod 0755 /Library/Extensions/LatSOFAudio.kext/Contents/MacOS/LatSOFAudio
sudo kmutil load -p /Library/Extensions/LatSOFAudio.kext
```

If macOS asks, allow it in System Settings -> Privacy & Security, then
reboot. Check after the reboot:

```bash
kextstat | grep -i latsof            # com.hackintosh.LatSOFAudio (1.0.1)
ioreg -l -w0 | grep -E 'FW-Ready|Topology'
system_profiler SPAudioDataType | grep -A6 'LatSOF DMIC'
```

This repository ships **no prebuilt binaries**. Upstream's prebuilt
2-channel kext zip and the prebuilt `latsof-default-input` tool were removed;
build both from source with `kext/build.sh` as shown above.

### Rollback

Remove `/Library/Extensions/LatSOFAudio.kext`, restore your backup copy (or
reinstall the upstream build) with the same commands as above, run
`sudo kmutil load -p` on it, and reboot.

## Known limits

- **Tiger Lake and SOF IPC3 only.** Tested on one HP model.
- The **channel count and PDM layout are fixed in the code** (2 PDM
  controllers, 4 channels), not read from the machine's ACPI NHLT table.
  Other laptops with a different microphone layout need code changes.
- The 4 channels are exposed raw (no beamforming and no stereo downmix).
  Many apps only read channels 1-2, which are the same microphone pair as
  the upstream 2-channel build.
- The default software gain (+30 dB) is high: loud or close sounds reach
  0 dBFS and clip.
- Names are not changed in the code yet: the bundle id is still
  `com.hackintosh.LatSOFAudio`, the classes are still `LatSOF*`, and the
  device reports the manufacturer "Dell Latitude 3410". That keeps this
  release byte-identical to the verified build. The rename (bundle id,
  manufacturer string -> HP) is planned for **1.1** and needs its own
  install test.

## Based on

DexterSLamb/CmlSOFAudio -> shubhambanekar/LatSOFAudio (Dell Latitude 3410)
-> macintelk/LatSOFAudio (Tiger Lake build) -> hpSOFAudio.
See [CREDITS.md](CREDITS.md) and [NOTICE](NOTICE). Licenses are unchanged
(see [LICENSE](LICENSE), [LICENSE.sof](LICENSE.sof), NOTICE).

---

*Upstream README (LatSOF-Audio), unchanged:*

# LatSOF-Audio — Sound Open Firmware (SOF) DMIC microphone driver for macOS

**Bring Intel Smart Sound Technology (SST / cAVS) digital microphones (DMIC) to macOS — as a real, native IOAudio input device.**

This is a single macOS kernel extension (kext) that implements, entirely in-kernel:

- an HDA controller companion for the Intel cAVS 1.8 DSP (Comet Lake),
- the **Sound Open Firmware (SOF)** boot pipeline: ROM handshake → CL (clean loader) DMA transfer → firmware bring-up → IPC round-trip,
- SOF topology parsing (8 widgets verified) and DMIC capture via the DSP's HDAS DMA engine,
- a native `IOAudioEngine` (`LatSOFKernelAudioEngine`, device name `imic`) that macOS treats as the **default system microphone** — Voice Memos, QuickTime, browsers, and every Core Audio app just work,
- a UserClient "lab console" (sysctl-driven experiment knobs) plus a fully automatic production boot path.

Verified working: **Lenovo XiaoXin 13 (Comet Lake i7-10710U, Realtek ALC257, cAVS 1.8)** on macOS Sequoia 15, OpenCore. The architecture and the debugging methodology generalize to other cAVS platforms (ICL / TGL) — see [docs/ADAPTING.md](docs/ADAPTING.md).

> Why this exists: on Comet Lake laptops, AppleHDA only drives the Realtek codec's analog path. The on-die DSP that owns the PDM digital microphones is **never initialized by macOS at all** — the DMICs are physically wired to the DSP, not to the codec, so no AppleHDA layout patch or DeviceProperties injection can ever bring them up. Linux solved this years ago with SOF; this project ports that capability into a macOS kext.

## The five-layer onion (what actually blocks DMIC on macOS)

Reproducing this on another machine means peeling all five layers, in roughly this order:

1. **VT-d silently kills DSP-side DMA.** The DSP master's PCIe fetches have no mapping in the macOS VT-d domain and are dropped with *zero* error bits set. Fix: OpenCore `Kernel → Quirks → DisableIoMapper = true` (cost ≈ 0 on hackintosh).
2. **BDL address truncation.** With VT-d off, `IODMACommand` with 32-bit address bits force-remaps >4 GB physical pages into a bogus <4 GB bus address (`bdlBus ≠ bdlPhys`) → the ROM/loader reads garbage descriptors. Fix: use 64-bit BDL addressing (`abits=64`), matching what Linux does on CML.
3. **Never hijack the HDA command ring while AppleHDA is alive.** An early design let the kext answer codec verbs on the CORB/RIRB ring ("hdaInit=3"). Once SOF firmware stays resident, this desyncs AppleHDA's codec command channel (58 in-flight verbs swallowed) and AppleHDA's playback StartIO deadlocks forever on a controller lock — full system freeze when any app plays audio. Production mode uses `hdaInit=0` and touches nothing AppleHDA owns.
4. **Productization.** Boot-time auto-load: the retry engine synthesizes a production parameter string, defers DSP init off the matching thread, and arms itself — microphone is ready ~3.5 s after boot with zero user action. Fuses: boot-arg `latsof-auto=0` (persistent) or `sysctl kern.latsof_lab="auto=0"` (runtime).
5. **TCC.** After all of the above, apps still record silence if macOS privacy (TCC) hasn't granted them microphone access. Engine logs are the giveaway: audio flows, app gets nothing. Grant via System Settings, or note that TCC is evaluated **at app launch** — fully quit (Cmd+Q) and relaunch.

The full forensic debugging story — spindump deadlock evidence, the DPIB read-only watershed, the "one boot = 8 experiments" budget, A/B boot matrices — is in [docs/JOURNEY.md](docs/JOURNEY.md).

## Architecture

```
                     macOS kernel
┌──────────────────────────────────────────────────────────┐
│  LatSOFAudio.kext                                        │
│                                                          │
│  IOAudioEngine (imic) ← LatSOFKernelAudio (default dIn)  │
│        │ capture: cycle-wheel DMIC DMA, jackPoll engine  │
│        ▼                                                 │
│  LatSOFAudioDevice                                       │
│   ├─ HDA controller regs (PCI 0x1f.3, cAVS 1.8)          │
│   ├─ SOF firmware: .incbin → CL loader → ROM handshake   │
│   ├─ IPC mailbox (ROUND-TRIP verified, topology parse)   │
│   ├─ HDAS DMA capture streams (64-bit BDL)               │
│   ├─ Product auto-load (defer → ARMED → engine)          │
│   └─ UserClient lab console (sysctl experiment knobs)    │
└──────────────────────────────────────────────────────────┘
        │ PCI / HDAS                    │ I2C (codec vol)
        ▼                               ▼
   Intel cAVS DSP ── SOF fw (sof-tgl.ri, cAVS 2.5) ── DMIC PDM ×2
   (AppleHDA keeps the ALC257 analog codec: speakers + headset — untouched)
```

Key design point: **coexistence**. AppleHDA keeps full ownership of the codec (speakers/headset). This kext only drives the DSP/DMIC side, shares the controller carefully (power-state awareness, borrowed-stream guards, idle gating of all AFG/I2C polling), and exposes an emergency kill-switch so a bad load can never take playback down with it.

## Requirements

- Intel platform with cAVS 1.x DSP exposing DMIC (Comet Lake verified; ICL/TGL need firmware/topology swap)
- OpenCore (or Clover) with `DisableIoMapper=true` or VT-d correctly mapped
- macOS with Command Line Tools (kext builds with plain clang, no Xcode project needed)
- Ability to rebuild AuxKC / disable Kernel Extension User Consent (`kmutil create -z`, or boot-args per your setup)
- The SOF firmware blob for your SoC — this build embeds `sof-tgl.ri` (Tiger Lake); get it from [sof-bin releases](https://github.com/thesofproject/sof-bin/releases)

## Build

```bash
git clone https://github.com/pokipoi/LatSOF-Audio.git
cd LatSOF-Audio/kext
# drop your firmware in place (Tiger Lake build uses sof-tgl.ri):
cp ~/Downloads/sof-tgl.ri LatSOFAudio/Firmware/
make                # → LatSOFAudio.kext (x86_64)
```

## Install & use

```bash
# after disabling kext consent for this boot / rebuilding AuxKC:
sudo kmutil install --volume / --path-with-history ./LatSOFAudio.kext
sudo kmutil create -z   # rebuild auxiliary kernel collection without consent prompt
```

Reboot. That's it — no per-boot commands. Check:

```bash
log show --last 2m --predicate 'eventMessage CONTAINS "LatSOF"'
# expect: cl OK rom=0x00000005 (FW_ENTERED), IPC ROUND-TRIP OK, Topology 8 OK
```

The engine registers as the default input; any app can record immediately.

## Safety fuses

| Fuse | Scope | Effect |
|---|---|---|
| boot-arg `latsof-auto=0` | next boot | disable production auto-load entirely (kext stays parked) |
| `sudo sysctl -w kern.latsof_lab="auto=0"` | running system | same, without reboot |
| explicit lab string via `kern.latsof_lab` | one shot | override any production default for a single experiment |

## Documentation

- [docs/JOURNEY.md](docs/JOURNEY.md) — the complete debugging campaign: every wrong turn, the forensics that caught a kernel deadlock, and the winning data chain.
- [docs/ADAPTING.md](docs/ADAPTING.md) — porting guide for other laptops/SoCs/codecs, and which of the five layers apply where.

## License

MIT — see [LICENSE](LICENSE).
SOF firmware is fetched at build time from [sof-bin](https://github.com/thesofproject/sof-bin) (BSD-3-Clause / GPL-2.0 by Intel, NXP et al.) and is not redistributed here.

## Keywords / discovery

`hackintosh` `dmic` `digital microphone` `sound open firmware` `sof` `intel smart sound` `cavs` `cml` `comet lake` `alc257` `realtek` `kext` `applehda` `opencore` `ioaudio` `kernel extension` `macos sequoia` `lenovo xiaoxin 13` `hda` `dsp firmware` `ipc` `bdm` `corb rirb`
