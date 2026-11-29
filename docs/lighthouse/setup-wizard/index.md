# Setup Wizard

!!! note "Backup Controls"
    Lighthouse has a few backup interfaces to manually adjust settings and control the service.
    
    - Visiting `lighthouse.local/files` will bring up a small fileserver that will allow you to view and edit config and job files manually.
    - Visiting `lighthouse.local/rescue` will bring up a rescue control panel which will allow you to restart the Lighthouse service, and watch for errors in the log.

1. After loading the Lighthouse website for the first time, you should see setup wizard has begun automatically. Click the `Connect` button to have Lighthouse find your machine's serial port automatically. Alternatively, you may manually enter your machine's serial port if you know it and auto-connect fails. Once you're connected, hit `Confirm`.
    ![](img/lh-connect.webp)

1. Do the same process with the cameras. First, hit `Connect` to attempt to have Lighthouse auto-detect your cameras. You may manually add the path to them if you wish. Hit `Confirm`.
    ![](img/lh-camera.webp)

1. Select your machine's hardware version. The default settings should be pretty close to your machine's true values, and any errors will be fixed automatically in calibration, or available to manually change later.
    ![](img/lh-pick-version.webp)

1. Lighthouse has disabled your machine's stepper motor drivers. Level the nozzles manually so that they won't collide with anything in the work area, and hit `Continue`. When homing completes, hit `Confirm`.
    ![](img/lh-mech-home.webp)
    ![](img/lh-mech-home-done.webp)

1. Next up is visual homing. Hit `Continue`, and the machine will jog to approximately where your machine's homing fiducial is.
    ![](img/lh-visual-home.webp)

    If it was able to find the fiducial correctly, you should see a red circle indicating the found fiducial. Click `Confirm`.
    ![](img/lh-visual-home-result.webp)

    If no fiducial was found, you can scroll down on the right window and adjust the Diameter Margin and Light Sensitivity and click `Retry` until the fiducial is found.
    ![](img/lh-visual-home-fail.webp)
    ![](img/lh-visual-home-adjust.webp)
    ![](img/lh-visual-home-result.webp)

    If you still cannot get the fiducial to be detected, you can manually jog the camera to the center of the fiducial with the jog controls, and click `Manual` to confirm.

1. primary nozzle, will jog above fid. adjust so it's perfectly covering homing fid., confirm
    ![](img/lh-primary.webp)
    ![](img/lh-primary-moving.webp)
    ![](img/primary-on-fid.webp)
    ![](img/lh-primary-adjust.webp)

1. bottom cam, continue, adjust manually if needed. then continue
    ![](img/lh-bottom-cam.webp)
    ![](img/lh-bottom-cam-result.webp)
    

1. auto px/mm, going to take a second, it'll hop around. cool output image, hit confirm
    ![](img/lh-bottom-cam-visualization.webp)

1. second nozzle, hit confirm, will find with vision, confirm or adjust manually
    ![](img/lh-second-nozzle.webp)
    ![](img/lh-second-nozzle-result.webp)

1. when you're done, you'll see the settings page. anything you just set in the wizard, you can manually edit here.
    ![](img/lh-settings-page.webp)

Move on to [Job Setup](../job-setup/index.md).