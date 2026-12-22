# Raptor Lake-S port (8086:7a50): status and test ladder

Target: Acer Predator PHN16-71 (i5-13500HX, Raptor Lake-S PCH, subsystem 1025:170f), macOS 15, OpenCore.
Status: **verified (2026-12-17).** Steps 0-5 below passed on this machine and the microphone has been in use since 2026-11-28, so the
platform is marked verified and needs no boot-arg. Those runs predate the merge of the IPC4 work (`8086:51ca`). The merged code
was booted on 2026-12-22: the device appeared once the daemon opened the kext, and one 3 s recording (151552 frames requested) had no
missing, future or stale frames, no clock failures and a clean stop. Long sessions have not been repeated on it. This port is unrelated to the IPC4 path: it uses SOF IPC3, like Comet Lake.

## What Linux reports on this machine (Ubuntu live USB)

- `sof-audio-pci-intel-tgl`, PCI class 0x040100 (DSP enabled), "DMICs detected in NHLT tables: 2", HDA codec mask 1.
- IPC3, firmware `intel/sof/sof-rpl-s.ri`, version 2:2:0-57864, ABI 3:22:1: the same build as the Comet Lake image.
- Topology `sof-hda-generic-2ch.tplg`, the same file the existing `dmic-p10.ipc` blob was generated from, so the blob is reused as is.
- ALSA: card `sof-hda-dsp`, device 6 = DMIC (48 kHz), device 7 = DMIC16kHz.

## Firmware

sof-bin 2026.09.2 (the release the pane already pins): `sof/intel-signed/sof-rpl-s.ri` is a link to `sof-adl-s.ri`,
447232 bytes, SHA-256 `1bddc1c6e26de3ae37f914305a0d619fa51e1b2fa3ebc5a64550b3464cf13188`. Its extended manifest is 0x300 bytes
(payload starts with `$CPD`) and the 7 mailbox windows are identical to `sof-cnl.ri` (downbox 0xA0000, upbox 0x81000).
The pane extracts it and installs it as `/Library/Application Support/OhMyDSP/sof-rpl-s.ri`.

## Differences from Comet Lake handled in the code

| Item | Comet Lake-H (cAVS 1.8) | Raptor Lake-S (cAVS 2.5) | Source |
|---|---|---|---|
| Host-managed DSP cores | 0-3 (`0xF`) | core 0 only (`0x1`); 2 cores total | `cnl_chip_info` / `adls_chip_info` |
| Idle ADSPCS | `0x00000f0f` (measured) | `0x00000303` (measured, step 0) | read-only probe |
| Boot | `hda_dsp_cl_boot_firmware` | `hda_dsp_cl_boot_firmware_iccmax`: a 4 KiB capture stream is prepared (never run) around the ROM boot | `ohmydsp_iccmax=0` disables it |
| Code-loader stream | SD8, tag 2 | second output descriptor from GCAP (`in + 1`), tag 2 | same rule gives SD8 on CML |
| Firmware | `sof-cnl.ri` 557824 B | `sof-rpl-s.ri` 447232 B | sof-bin |

Not copied from Linux: the LTRP guardband change inside the ICCMAX boot (the exact field is unverified).

## Step 0 result (read-only probe, 2026-11-28)

- GCAP 0x9701: 7 inputs, 9 outputs (same as Comet Lake-H), so the code loader is SD8 / tag 2.
- AppleHDA uses SD0 (input, tag 1) and SD7 (output, tag 1). SD5 (capture) and SD8 (code loader) are untouched.
- ADSPCS 0x00000303: both cores powered off, in reset + stall. PGCTL 0x00000000, CGCTL 0x00fb09ff, EM2 0x84806000 (L1SEN set).
- Capabilities: PP @0x800 (PPCTL 0x40000000), SPIB @0x700, DRSM @0x1f00.

## Step 3 result (first live run, `-ohmydspexp ohmydsp_p2=1 ohmydsp_p3_dump=1`, 2026-11-28)

**FW_READY on real hardware.** ICCMAX stream prepared on SD5, code loader on SD8; core 0 power-up (CPA reads 0x03, core 1 reports
powered too), ROM ack, INIT_DONE (0x05000001), FW_ENTERED, FW_READY: version 2.2.0, ABI 0x03016001 (3:22:1), no extended data in the
mailbox (the manifest windows are used, as on Comet Lake). Teardown restored ADSPCS 0x0303, PGCTL, EM2 and CGCTL.

## Step 4 result (pipeline + 500 ms capture, `-ohmydspexp ohmydsp_p2=1 ohmydsp_p3_n=19 ohmydsp_p4=4`, 2026-11-28)

**PASS.** All 19 pipeline messages accepted (error=0), PCM_PARAMS / TRIG_START / TRIG_STOP / PCM_FREE accepted. SD5 DMA ran at
383.7 bytes/ms (expected 384 = 48 kHz, S32, 2 ch). 48080 samples, peak 84371456 (about -28 dBFS), 23924 non-zero: one channel live,
the other exactly zero, the same picture as on Comet Lake-H (docs/2026-11-06-mic-a-experiments.md), which the mic join already handles.
SD5 and ADSPCS restored afterwards.

## Step 5 result (live microphone, `-ohmydspexp`, 2026-11-28)

Kext prepared the live capture, ohmydspd opened the user client. On this boot coreaudiod logged
`HALS_PlugIn.cpp:1427 Caught exception trying to add device` 0.15 s after loading OhMyDSP.driver, so the device was missing (the five
earlier boots with the same driver added it normally). `sudo killall coreaudiod` fixed it: the device was activated, picked as default
input, and StartIO / "stream started" followed. It came back on the next live boot too (11:46), so it is not a one-off. In the failing boots coreaudiod throws right after creating the
real-time detector, while it is still registering the system's audio components (AudioComponentRegistrar / SandboxHelper); in the good
start it goes on to "Created node -Input ... 48000" and activates the device. The driver now
publishes the device only once the daemon has opened the kext (about 30 s after boot), which avoids that window.

## Test ladder (one restart per step, send the log after each)

Log: `ioreg -l -w0 -rc OhMyDSP > ohmydsp-log.txt` (the `phase1-log` property), about 40 s after login.

0. **Read-only probe.** Kext in OpenCore, no OhMyDSP boot-arg. (With `verified` still false in the platform table.) Expect the "not verified yet" line and the
   register dump: GCAP, the stream descriptors AppleHDA uses, ADSPCS. Check that SD5 (capture, `ohmydsp_sd`) and the code-loader
   descriptor are untouched.
1. **Install the pane**, press Install… (downloads `sof-rpl-s.ri`).
2. **Dry run:** `ohmydsp_p2=2 ohmydsp_p3_n=19`. Every write is logged, nothing is written.
3. **First real writes:** `-ohmydspexp ohmydsp_p2=1`. DSP power-up, ROM, firmware download, FW_READY, then full teardown.
4. **Pipeline + capture:** `-ohmydspexp ohmydsp_p2=1 ohmydsp_p3_n=19 ohmydsp_p4=4` (500 ms of DMA + TRIG_START, level statistics).
5. **Live microphone:** `-ohmydspexp` only; select *Internal Microphone (DMIC)* in Sound settings.

If a step hangs the boot: `-ohmydspoff`, or the spare OpenCore USB.

## Mic going mute during long calls (2026-12-17)

During Discord calls the microphone twice went silent after about an hour until the input was switched to another device and back. The kext's
log was not persisted, so the cause was not captured. One path that produces exactly this symptom: after 3 failed restarts in a minute the
session published silence until the client restarted the input. It now retries with a back-off (5 s, doubling to 60 s). The other candidate,
a ring wrap missed by a late tick, is already covered by the polling-gap check in `tickLive()`.
