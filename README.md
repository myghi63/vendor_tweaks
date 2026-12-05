## vendor_tweaks

Small ROM tweaks kept out of upstream repos. Each ROM has its own branch:

| Branch | Tweaks |
|--------|--------|
| `crDroid-16.0` | Fast-skip boot animation |
| `lineageOS-24.0` | no-IME-strip gestural overlay, burn-in protection, Cloudflare connectivity probes, userdebug-behaving recovery, UI thread on the prime core, no panel blank on fingerprint unlock |

### Cloudflare connectivity probes (`overlay/NetworkStackCaptivePortalOverlay`)

Static RRO (priority 150, target `com.android.networkstack` / `NetworkStackConfig`)
replacing the Google probes: captive portal HTTP/HTTPS `cp.cloudflare.com/generate_204`,
fallbacks Cloudflare + `connectivity-check.ubuntu.com`, DHCP-fallback DNS `1.1.1.1`/`1.0.0.1`.
Only HTTP 204 counts as "no portal"; the endpoints were verified 2026-11-23
(`one.one.one.one/generate_204` is 404 — do not use it as a probe URL).

Notes:
- A static RRO outranks the `Settings.Global captive_portal_*` keys, so
  `settings put global captive_portal_http_url ...` stops having effect; undo is
  removing the package, not the setting.
- Private DNS (Settings → Private DNS) has no resource hook; for Cloudflare DoT
  use hostname `one.one.one.one` (verified on port 853; `dns.cloudflare.com` is
  not a DoT endpoint). Opportunistic mode (the default) is the safe one: strict
  breaks on networks that block port 853.

### Recovery behaves like userdebug (`BoardConfig.mk`)

`BOARD_RECOVERY_IMAGE_PREPARE` appends `ro.build.type=userdebug`,
`ro.debuggable=1`, `ro.adb.secure=0` to the recovery ramdisk's `prop.default`,
which is only read in recovery mode — the system stays a plain `user` build.
In recovery this re-enables "Install anyway?" on foreign zip signatures,
downgrade/SPL prompts, Mount /system, Enable ADB, adb_keys + adb root and the
console; sideloading the ROM zip keeps it consistent because the recovery.img
inside the zip already carries these props (unlike rebuilding the recovery
separately, which the next ROM sideload would overwrite). The SELinux policy
still follows the build variant (user).

The device tree wires this repo softly, so the build skips it if it is not synced:

    $(call inherit-product-if-exists, vendor/tweaks/tweaks.mk)
    -include vendor/tweaks/BoardConfig.mk

### UI thread on the prime core (`patches/hardware/lineage/interfaces/0001`)

The power HAL writes the tgid of the app whose HWUI session is reporting frames
to `/proc/sys/walt/sched_pipeline_special`, so WALT's heavy-task placement
always puts that app's UI thread first (onto the X4), instead of picking by
average demand. Cleared when the session pauses or closes. Needs a WALT kernel
with `sched_heavy_nr` set by the device's powerhint.

### No panel blank on fingerprint unlock (`patches/frameworks/base/0003`)

With AOD off, an optical-fingerprint press lights the panel through the doze pulse
(`DOZE_REQUEST_PULSE` → `STATE_ON`). The pulse ending resolves to a doze screen state of OFF,
and the scan's wake-up (`WAKE_REASON_BIOMETRIC`) arrives a few ms later, so the framework runs
a full display OFF before the ON the wake-up asks for, and the panel driver powers the panel
down and back up in between (`DSI_CMD_SET_OFF`, then a second `DSI_CMD_SET_ON`). Measured on
onyx 2026-12-04: pulse end 22 ms after `Authenticated!`, wake-up 29 ms after it; when the OFF
is applied — 309 ms of OFF + 198 ms of ON, `Screen on took 515 ms`; in a cycle where the OFF
lost the race to the wake-up — no display power change at all, keyguard gone 48 ms after
`Authenticated!`.

`DozeScreenState` postpones the pulse-end display state by `PULSE_END_DOZE_STATE_DELAY`
(400 ms) and cancels it as soon as the device starts waking up
(`WakefulnessLifecycle.Observer#onStartedWakingUp`), so a successful unlock keeps the panel
Measured after the change on onyx 2026-12-04 (16 unlock cycles, AOD off): in the window
`Authenticated!` → +1 s, no `Dream requested to start dozing … screenState=OFF`, no
`UpdateDoze mDozeScreenState=1`, no `Screen on took`; wake-up 12-34 ms after `Authenticated!`,
dream stopped 34-51 ms after it, panel already lit and drawn 354-289 ms *before* it. The panel is
no longer powered down and back up inside the unlock. A pulse that ends without a wake-up (pick-up,
bedside) pays 400 ms of lit panel and then turns off as before — not measured.

### Logical camera for the power-button torch (`patches/frameworks/base/0004`)

Long-press power with the display off drives the flash through `getRearFlashCameraId()`,
which returns the first back-facing camera reporting `FLASH_INFO_AVAILABLE`. On onyx that is
the physical ultra-wide (camera 2: 1.6 mm lens, 4.57 mm sensor) — it reports a flash but has
no LED of its own, the shared flash unit being on the main module. `setTorchMode` on the
ultra-wide is accepted (the camera service reports `AVAILABLE_ON` and logs `Torch for camera
id 2 turned on`), but the HAL flash ioctl fails (`CSLHwCancelRequest` on the `TorchPipeline`,
`CSLHwFlash` ioctl `EINVAL` on the flash subdev) and no LED fires. Measured on onyx
2026-12-05: the button torch gave only the haptic, while the QS tile — `FlashlightControllerImpl`,
which prefers the logical camera — drives camera 3 and lights the flash.

This mirrors that selection: prefer a back-facing flash camera that has physical camera ids
(the logical camera the HAL routes the torch through when several cameras share one flash
unit), falling back to the first back-facing flash camera. On onyx this selects camera 3, the
main logical camera, which lights the flash. `TorchModeCallback` filters on `mRearFlashCameraId`,
so it now tracks the same camera the QS tile drives and the button and the tile stay in sync.
(The default camera third-party apps open with — also the ultra-wide, from the 3.0.303.0 HAL
enumeration — is a separate matter and is not changed here.)

### Patches

`patches/<project path>/*.patch` are applied by `vendorsetup.sh` whenever
`build/envsetup.sh` is sourced. `repo sync` discards them, so re-source it after
syncing. Check the output for `FAILED to apply`.

Already-applied patches are skipped through a reverse-apply check, which only
probes the top of the stack. A series whose commits touch the same files must
therefore ship as one squashed patch (see the GameSpace fork's
`patches/frameworks/base/0001`), so re-running the hook is idempotent. Keep the
per-feature series elsewhere (e.g. ~/gamespace-work/patches/los/) for history
and bisecting.

## License

Apache-2.0 (`LICENSE`).

- `patches/frameworks/base/0001-SystemUI-Implement-burn-in-protection-...patch`:
  derives from Paranoid Android / FlamingoOS code (Apache-2.0, headers preserved in
  the patch content), inherited through crDroid.
- `patches/frameworks/base/0002-NavigationBarModeGesturalOverlay-...patch`,
  `patches/frameworks/base/0003-SystemUI-keep-the-panel-lit-...patch`,
  `patches/frameworks/base/0004-PhoneWindowManager-prefer-the-logical-camera-...patch`, the
  vendorsetup hook and the mk wiring: original work under Apache-2.0.
