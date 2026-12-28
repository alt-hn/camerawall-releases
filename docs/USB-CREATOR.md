# CameraWall USB Creator 2.0.22

[Install on PC](USB-CREATOR.md) · [Add cameras](CAMERAS.md) · [Pair iPhone and play recordings](IPHONE.md)

**Back up both drives. The USB will be erased when you create the installer. The destination disk will be erased when you install. Disconnect all other data drives first. Auto is the default boot option.**

Use a separate test PC. Full offline installation on physical hardware has not been verified.

[Download USB Creator for Mac or Windows](https://github.com/alt-hn/camerawall-releases/releases/tag/creator-v2.0.22)

Under Assets, choose the universal .zip for macOS 13+ or the x64 .exe for Windows 10/11 with WebView2. No additional ISO is needed.

Screens show sample data. Red outlines identify the controls. Select an image for a closer look.

## Create the installer on Mac or Windows

Use a dedicated Intel or AMD x86-64 PC with UEFI, at least 2 GB of RAM and a disk of 24 GiB or more for the recorder. Prepare a 4 GB or larger USB drive. Connect a monitor and keyboard to the recorder.

### 1. Select the USB drive

On a computer with internet access, unzip the Mac download or open the Windows .exe. Plug in the USB, click Refresh and match its name and capacity in Target USB.

![Select the USB drive](guide/usb-en.webp)

### 2. Write the installer

Check your backup before clicking Erase USB & create installer. This erases the entire selected USB. Allow the app to access that drive. Leave it connected while Creator downloads, writes and reads it back.

![Write the installer](guide/erase-en.webp)

### 3. Wait for the checksum to match

If macOS asks to initialize the disk, choose Ignore. Cancel any Windows format prompt. Only remove the USB when the status at the bottom says it is safe to remove.

![Wait for the checksum to match](guide/verified-en.webp)

## Install the recorder and sign in

These diagrams use the English text from the offline installer. Disk names and IP addresses are examples. Keep the PC connected to power. The USB can install offline.

### 1. Use the arrow keys to select Manual

Start the dedicated PC with the USB plugged in. In the PC boot menu choose the UEFI entry for the USB. Immediately highlight Manual - choose disk / Disk options and press Enter. Auto is selected by default after five seconds and can erase a disk automatically.

![Installer diagram. Use the arrow keys to select Manual](guide/boot-en.webp)

### 2. Identify the destination disk

Match the drive model and capacity to the disk you backed up. Choose its Ready row. If the disk is missing, choose Rescan disks. Choose Cancel if you cannot identify it.

![Installer diagram. Identify the destination disk](guide/disk-en.webp)

### 3. Select Install CameraWall

Check the disk shown at the top. Select Install CameraWall for a fresh installation. Skip Clean disk and Format a partition. They are separate destructive operations.

![Installer diagram. Select Install CameraWall](guide/install-en.webp)

### 4. Confirm only on the correct disk

Confirm erases the selected disk, including its operating system and files. Choose Back if anything differs. Wait for installation to finish before removing the USB.

![Installer diagram. Confirm only on the correct disk](guide/confirm-disk-en.webp)

### 5. Find the address and web password

Connect Ethernet to your router and restart from the installed disk. Look for Boot check: PASS. On another device on the same trusted network, open the address after CameraWall READY. Use the initial web password. The Linux password is for the operating system.

![Installer diagram. Find the address and web password](guide/ready-en.webp)

### 6. Sign in as Administrator

Choose Administrator, enter the web password and click Sign in. If the page does not open, check the Ethernet cable, the IP shown on the PC and whether both devices are on the same network.

![Sign in as Administrator](guide/login-en.webp)

**[Next → Add a camera](CAMERAS.md)**

[Technical details in Vietnamese](USB-CREATOR-VI.md) · [Validation](USB-CREATOR-2-VALIDATION.md)
