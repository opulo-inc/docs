---
title: "Installing Lighthouse"
linkTitle: "Installing Lighthouse"
weight: 2
type: docs
description: >
 Installing Lighthouse onto your computer
---

## Writing the OS

1. Download and install the [Raspberry Pi Imager](https://www.raspberrypi.com/software/). We’ll use this to load the base OS onto the flash drive.
1. Insert the micro SD card into your computer.
1. Flashing the OS
    1. Select Raspberry Pi 4, then hit next.
        ![](img/rpi-device.webp)
    1. OS: scroll down to Raspberry Pi OS (other). Select Raspberry Pi OS Lite (64-bit).
        ![](img/rpi-os.webp)
    1. Select your SD Card, and hit next.
        ![](img/rpi-storage.webp)
    1. Enter `lighthouse` as your hostname.
        ![](img/rpi-hostname.webp)
    1. Select the correct localization information.
        ![](img/rpi-local.webp)
    1. Enter `pi` as the username, and a password you won’t forget.
        ![](img/rpi-username.webp)
    1. On the wifi page, only enter your wifi credentials if you don't plan on using ethernet. Ethernet connection is recommended.
        ![](img/rpi-wifi.webp)
    9. It will ask you to configure SSH access. Make sure **Enable SSH** is on. You can leave the authentication as password authentication, though if you're comfortable with SSH keys you can also do that.
        ![](img/rpi-ssh.webp)
    10. It will ask you to configure Raspberry Pi Connect. You can leave this **off**.
        ![](img/rpi-connect.webp)
    11. Start writing the image.
        ![](img/rpi-write.webp)

## Connecting the Pi with the machine

If you haven't already, connect your Raspberry Pi to your machine:

1. Connect both camera USB cables to the Pi's USB ports.
2. Connect the motherboard's USB cable to the Pi.
1. If your Pi included heatsinks and/or a fan, it might be a good idea to go ahead and add those.

## Bring the Pi up

1. Disconnect the Pi from power if it's powered.
2. Insert the SD card into the Pi. The slot is on the bottom and it's **not** spring loaded.
3. Reconnect power to the Pi and wait a minute or two for it to boot.
4. Make sure that it's connected to the network using your host computer to `ping lighthouse.local`. If you can't ping it, see [Raspberry Pi's guide on remote access][pi-remote].
    ![ping](img/ping.webp)
5. Ensure you can ssh into the Pi using `ssh pi@lighthouse.local`.
6. If you can ping and ssh into your Pi, you're ready to install! You can exit the ssh session for the next section.

[pi-remote]: https://www.raspberrypi.com/documentation/computers/remote-access.html#resolve-raspberrypi-local-with-mdns

## Deploy Lighthouse

If you haven't already, download the Lighthouse archive from the most recent GitHub release. After downloading it onto your computer, extract it (`tar xzf lighthouse-deploy-{version}.tar.gz`), it should contain:

- `README.md` which is this file
- `deploy.sh` which is the deployment script
- `glimmer.tar.gz` which is the deployment archive

Then open a terminal and `cd` into where you extracted the archive and run `./deploy.sh`. It will handle copying over files and running the installer on the Pi over `ssh`. It will prompt you for the user's password a few times. Once it's finished, your Pi should restart and begin running Lighthouse.

If anything goes wrong, the script will save all of the output to a `deploy.log` file. Be sure to include this in your GitHub issue if this happens.

## Open Glimmer

Once deployed, You should be able to open `https://lighthouse.local` in your web browser. You may see an "insecure site" warning, this can be ignored - it's because Lighthouse currently uses a self-signed HTTPS certificate. If you see the Lighthouse UI, you're set to move on to the [Setup Wizard](./../setup-wizard/index.md)!

