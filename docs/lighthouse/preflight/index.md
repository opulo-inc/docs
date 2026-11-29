# Preflight

1. Preflight begins with a visual home to ensure all measurements taken are accurate.

    ![](img/visual-home.webp)

1. Feeders, by default, are not configured. Click the slider icon to confirm the feeder's settings.

    ![](img/feeders-not-configured.webp)

1. Enter the slot address of the feeder and click `Check` to find the feeder.

    ![](img/configure-a-feeder.webp)

1. The field will show `Present` if the feeder was found.

    ![](img/feeder-present.webp)

1. Jog the nozzle tip to the pick position of a component in the feeder. Enter in the correct part, nozzle, rotation, and feed distance.

    ![](img/feeder-pick-position.webp)

1. With all feeders configured, you can Confirm to continue.

    ![](img/configured-feeders.webp)

1. Attempt to find Fid 1. On a first run, Lighthouse does not yet know where to look, so it will fail to find it.

    ![](img/check-fid-1.webp)
    ![](img/missed-fid-1.webp)

1. Jog the camera to the fiducial, and retry vision to find it.

    ![](img/jog-to-fid-1.webp)
    ![](img/found-fid-1.webp)

1. Repeat for the other fiducials.

    ![](img/fid-2.webp)

1. Review the fiducial scan report for any errors.

    ![](img/fid-overview.webp)

1. Review the Preflight report for any errors. Click `Start Flight` when confirmed.

    ![](img/preflight-overview.webp)
    ![](img/flight.webp)

Move on to [flight](../flight/index.md).