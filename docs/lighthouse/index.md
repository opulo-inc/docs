# Lighthouse

Lighthouse is fully open source pick and place control software, developed by Opulo. It is intended to run on a Raspberry Pi 4 or newer, and host the UI as a website over the network, similar to Octoprint.

![ui photo](/lighthouse/img/lighthouse-ui.webp)

!!! warning "BETA"
    Lighthouse is currently in BETA. This means that there are likely bugs, and many features are missing. Lighthouse is *not* currently intended for production use, but if you're willing to test, we'd love any and all feedback! Filling out an Issue on Github is the best way to report an issue.

We have lots of features on our roadmap. A non-comprehensive list follows:

- Altium and EasyEDA import
- UI refresh
- Scripting Support
- Composite vision
- Determining board pose without fiducials
- Setting feeder pick position with the camera
- Pneumatic Z probing
- Automatic updates
- Wifi configuration after boot
- Click to jog in camera feed
- And many, many more

## Materials

Before installing, you'll need a few things:

- A LumenPnP. Any version will work, but v4 has been tested the most.
- A Raspberry Pi 4B with at least 4GB of RAM
- An SD card with at least 16GB of storage
- The lighthouse `.tar.gz` file (download from the [latest Github release]())
- A computer to help with setup (preferably Mac or Linux)
- To be comfortable with a bit of command line work

!!! note "What is `glimmer`?"
    Glimmer is the codename for Lighthouse that we used during development. You'll likely see glimmer written throughout the codebase and during install.

Next, let's install [Lighthouse](/lighthouse/install/index.md).