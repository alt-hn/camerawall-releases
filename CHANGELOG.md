## USB Creator 2.0.19 — 2026-11-23

## USB Creator 2.0.22

Newly installed recorder disks start Debian immediately with GRUB timeout zero on normal and recordfail boots. The USB installer keeps its installation and recovery choices. The Windows and macOS tools embed the same installer policy.


- Show package and disk errors at the top of the installer error dialog. The graphical and text installers include the full available syslog and APT terminal log, with credential-related lines hidden.
- Report the selected disk and boot verification failures on screen. The installed GRUB menu starts Debian after three seconds.

## USB Creator 2.0.17

- Default to Auto and keep the selected target through preparation and retries in both modes.
- Release target-owned mounts and swap, clear software read-only flags, and offer retry on the same disk if preparation still fails.
- Put whole-disk partition cleanup directly on the selected-disk screen.
- Add disk options to delete all partitions or format a selected partition as ext4.
- Verify that the system and EFI partitions are on the selected disk, and prefer
  its matching UEFI entry for the first reboot when the firmware allows it.

## USB Creator 2.0.11 — 2026-11-09

- Add manual target selection and open it when automatic selection finds no eligible disk.
- Confirm the selected disk once, clear its old partition map and filesystem headers,
  and let Debian create a fresh GPT and EFI filesystem. Keep the installer USB and
  other disks read-only.

## USB Creator 2.0.4 — 2026-11-08

- Keep graphical installer controls inside a padded 1024×600 safe area when
  the framebuffer reports a larger screen.
- Use only the partition confirmation questions provided by Debian Installer
  and show a visible error if disk preparation fails.

## USB Creator 2.0.3 — 2026-11-07

- Sign and notarize the universal macOS release for Gatekeeper.

## USB Creator 2.0.2 — 2026-11-07

- Show the USB boot menu for 10 seconds when an existing CameraWall installation
  is detected. The installed system remains the default and reinstall is an
  explicit choice.
- Resolve the latest public CameraWall release before checking the download
  cache. Verify the matching backend and HDMI renderer before preparing the USB.
- Include the native HDMI runtime and install the appliance helper for recording
  HDD and network administration.

## USB Creator 2.0.0 — 2026-11-07

- English/Vietnamese UI, OS-language default and persistent manual selection.
- Replace Python/Tk desktop runtime with compiled Go + Wails for macOS/Windows.
- Per-stage and per-file byte progress, cache/checksum state, transfer speed,
  elapsed time, retry details and action log. Cancel/resume preparation from cache.
- Port verified offline composition and guarded raw write/readback to Go.
- macOS requests device authorization through authopen before downloading.
- Flush macOS raw USB devices with DKIOCSYNCHRONIZECACHE, fixing the error at
  100% write before checksum readback. Explain the separate macOS unreadable-media notice.
- Compact 880×650 interface and new USB/camera app icon with editable SVG source.
- The Python 1.0.1 fix was superseded before publication. Full physical offline
  installation remains for the owner's testing; no custom ISO is published.

## USB Creator 1.0.1 — 2026-11-07

- macOS: replace the AppleScript/root raw-device open with Apple's authopen
  descriptor authorization, requested for the selected USB before downloading.
- Declare the removable-volume usage description; preserve device revalidation,
  checksum verification and unprivileged GUI. Cancelling permission writes nothing.
- Fix based on a physical Mac EPERM report; full offline installation remains
  unverified. No cache deletion or physical USB flashing during this fix.

## USB Creator 1.0.0 offline — 2026-11-07

- Download official Debian media, dependency packages, CameraWall and AI assets directly; compose bootable media locally instead of downloading a custom CameraWall ISO.
- Bundle a verified local APT repository and firstboot cache for installation without any network.
- Preserve zero-input target installation, boot-disk exclusion and root appliance behavior.

## USB installer 0.3.0 / USB Creator 1.0.0 — 2026-11-06

- Native macOS/Windows USB Creator downloads a pinned ISO, writes the boot image and verifies readback.
- Pin current application alpha.40 and run the appliance backend as root through a persistent service drop-in.
- Keep the existing zero-input, smallest eligible non-boot disk installation policy.

## USB installer 0.2.0 — 2026-11-06

- Boot and install automatically without keyboard/mouse input; choose the smallest eligible non-boot disk.
- Allow HDD/SSD/eMMC and separate USB destinations; resolve and protect the actual boot-medium parent disk.
- Generate a unique Linux administrator password and show initial credentials only on the local display.
- Boot the installed OS when the installer USB remains inserted, preventing repeat installation after a successful OS setup.

## USB installer 0.1.0 — 2026-11-03

- Separate bootable Debian 12.15 amd64 UEFI USB installer, pinning CameraWall alpha.29.
- Guarded SSD/eMMC selection, explicit erase confirmation and read-only protection for other disks.
- Automatic firstboot installation with verified resumable downloads and offline CPU analytics dependencies/models.
- Vietnamese Windows/macOS/Linux flash guide, recovery instructions and explicit validation limits.
- USB prerelease publishing verifies GitHub asset digests and leaves application latest-release selection unchanged.

# Changelog

## v0.1.0-alpha.3

- Add ONVIF camera discovery and automatic main/substream setup, with optional persistent Auto scans every minute and at startup. Passwords are encrypted, repeat scans skip existing cameras, and new-camera recording is explicitly selected.
- Add English/Vietnamese Web UI, remembered language selection, Vietnamese setup instructions and separately configurable native display language.
- Add independent optional Qt 6/GStreamer native renderer packages, headless/display/hybrid modes, EGLFS/DRM preflight, Wayland kiosk fallback and a separate boot service.
- Verify real multicast/SOAP discovery through decoded RTSP recording, plus a sixteen-tile native software-rendered wall and recording continuity during renderer crashes. Physical HDMI/EGLFS and GPU decoding remain unverified.
- Keep alpha.1/alpha.2 artifacts unchanged.

## v0.1.0-alpha.2

- Keep the first reconnect deadline when live-view stall and socket-close notifications repeat.
- Preserve original recording file times during stream-copy repair, so delayed recovery keeps the recording on its original date.
- Add automated timer and recording-repair regressions, plus an actual near-full isolated filesystem test.
- Alpha.1 artifacts remain unchanged; its release notes document the two recovery limitations.

## v0.1.0-alpha.1

Initial evaluation prerelease:

- Authenticated RTSP live wall with 1×1, 2×2, 3×3 and 4×4 selections, substream preview and main-stream expansion.
- Encrypted camera configuration, up to 16 cameras, supervised continuous stream-copy Matroska recording and optional audio.
- Searchable SQLite recording index, authenticated playback/remux and original-segment download.
- Retention, quota and free-space rotation with playback protection, volume identity checks and interrupted-recording reconciliation.
- Embedded responsive web UI, systemd installation, upgrades that retain recordings, Linux AMD64/ARM64 packages and SHA-256 checksums.

See the release's validation attachment for measured synthetic-stream performance, exact test evidence and deployment limitations. This is an alpha, including limited browser playback seeking and unverified Proxmox/OS/full-resolution long-duration combinations.
