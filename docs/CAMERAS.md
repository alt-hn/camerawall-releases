# Add cameras in CameraWall

[Install on PC](USB-CREATOR.md) · [Add cameras](CAMERAS.md) · [Pair iPhone and play recordings](IPHONE.md)

Screens show sample data. Red outlines identify the controls. Select an image for a closer look.

Choose ONVIF or manual RTSP, then save and check recording. For shared credentials and factory network settings, use the last two sections.

## Find a camera with ONVIF

Power the camera and connect it to the recorder’s network. Enable ONVIF in the camera settings. Some models require a separate ONVIF user with video access.

### 1. On a small screen, tap Menu

Open the recorder address in your browser. If the sidebar is hidden, tap Menu. On a desktop with the sidebar open, go straight to the next step.

![On a small screen, tap Menu](guide/menu-en.webp)

### 2. Open Cameras

In the recorder’s web interface, choose Cameras in the left menu.

![Open Cameras](guide/nav-en.webp)

### 3. Click Scan again

Wait for the search to finish. A camera may already have been added with saved credentials. If its card shows Edit, check its recording status before adding anything else.

![Click Scan again](guide/scan-en.webp)

### 4. Identify the camera

Match the IP address to your camera and click Set up camera on its card. If you know the IP but no card appears, click Add camera and keep ONVIF selected.

![Identify the camera](guide/found-en.webp)

### 5. Enter the camera account

Give the camera a name, check the camera IP and enter its ONVIF username and password. Use the camera’s account here. Keep the recorder administrator password private.

![Enter the camera account](guide/onvif-en.webp)

### 6. Test the video stream

Click Test connection. If a channel selector appears, choose the desired channel. Look for Video stream verified on the main stream. If it fails, check the IP, account and video permissions.

![Test the video stream](guide/test-en.webp)

If the test passed, skip manual RTSP and go to Save the camera below.

## Add a camera with its RTSP URL

Use this option if you already have a working stream URL or the camera does not support ONVIF. Get the complete path from the camera settings or its manufacturer.

### 1. Choose Cameras → Add camera

In the top toolbar choose Add camera. Enter a name that tells you where the camera is.

![Choose Cameras → Add camera](guide/add-en.webp)

### 2. Choose Manual RTSP URLs

Under Connection setup, choose Manual RTSP URLs. Paste your full rtsp:// address into Main RTSP URL. Leave Substream blank if you have just one stream. The example path varies by model.

![Choose Manual RTSP URLs](guide/manual-en.webp)

### 3. Click Test connection

Check that the main stream is verified. If it fails, check the RTSP port, path and access credentials. A second result appears only if you supplied a substream. Keep URLs with passwords private.

![Click Test connection](guide/test-en.webp)

## Save the camera and verify recording

Follow these steps after testing either an ONVIF or a manual RTSP connection.

### 1. Enable recording

Under Recording and recognition, tick Enable recording. Choose Main stream for full resolution. Leave recording off if you only want live viewing.

![Enable recording](guide/record-en.webp)

### 2. Click Save camera

Use the button at the bottom right. If it is disabled, check the main URL or run Test connection again for ONVIF.

![Click Save camera](guide/save-en.webp)

### 3. Check the camera card

Look for Recording: On and the recording status. Once a video has been saved, open Playback and play a saved moment to verify that video is available.

![Check the camera card](guide/saved-en.webp)

## Scan with a shared ONVIF account

Use this only for cameras you intend to add together. Scan each group with different credentials separately.

### 1. Expand Camera credentials and options

Scroll to the bottom of Cameras and enter the shared ONVIF username and password. A specific ONVIF device address is optional.

![Expand Camera credentials and options](guide/options-en.webp)

### 2. Choose recording and click Save and scan

Select continuous recording for new cameras if needed. Leave Auto mode off for a single scan. Turn it on only for repeated discovery. Check the cards of the newly added cameras.

![Choose recording and click Save and scan](guide/batch-en.webp)

## Set up a camera with a factory IP

For compatible Hikvision and XMEye devices on the same Ethernet network. Applying changes can interrupt an existing connection. Only proceed if you manage this camera.

### 1. Open Scan & auto setup

From Cameras, choose this option if the camera has a factory address on a different subnet or needs activation.

![Open Scan & auto setup](guide/auto-en.webp)

### 2. Select the Ethernet interface

Choose the recorder interface connected to the cameras and click Scan cameras. Scanning alone does not change their settings.

![Select the Ethernet interface](guide/network-en.webp)

### 3. Match the MAC address

Compare the model and MAC with the label on the camera. Click Set up beside the matching device.

![Match the MAC address](guide/device-en.webp)

### 4. Review the proposed IP

Choose an unused address in the recorder subnet, outside the router’s DHCP pool. Check the gateway and camera name.

![Review the proposed IP](guide/address-en.webp)

### 5. Enter the camera credentials

Enter the current camera password or set and confirm a new password if activation is required. Choose whether to record, then select Initialize, configure & add.

![Enter the camera credentials](guide/init-en.webp)

### 6. Review changes before applying

Verify the MAC and old and new IP addresses. Confirm automatic setup may change network settings or the password. Keep the window open while the recorder checks video. Wait for success before checking the camera card.

![Review changes before applying](guide/confirm-en.webp)

[Install on PC](USB-CREATOR.md) · [Add cameras](CAMERAS.md) · [Pair iPhone and play recordings](IPHONE.md)
