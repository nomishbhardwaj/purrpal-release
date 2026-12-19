# PurrPal updates

Update files for PurrPal, the cat that lives on a Waveshare ESP32-S3-Touch-AMOLED-2.06.

On the device: **Settings > Software update > Check for updates**. The device reads `manifest.json` from this
repository and, when you ask it to, downloads the program image named there. It checks the image's length and SHA-256
before using it, and goes back to the previous version by itself if the new one does not start.

The device never looks here by itself, and it sends nothing about you when it does.

This repository holds only built files, no source code. Nothing here needs to be downloaded by hand.
