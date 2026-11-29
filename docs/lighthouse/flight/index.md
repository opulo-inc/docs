# Flight

1. This is the UI of Flight. It's broken in three main parts: the placement queue (red), the placement status (orange), and the progress buttons (green). Clicking `Resume` will run the job autonomously. Clicking `Advance` will step the job through step by step. We'll do the first few parts by clicking `Advance`.

    ![](img/flight-overview.webp)

1. Click `Advance` until you see D1's status switch to `Started`. Click `Advance` again to actually feed the feeder.

    ![](img/about-to-feed.webp)
    ![](img/feeding.webp)

1. If the feed finished successfully, it will report success. You'll notice the four stages of a placement population (feed, pick, align, place) are always shown on the right side, along with the next action in the queue.

    ![](img/fed.webp)

1. Click `Advance` again to pick the component.

    ![](img/picked.webp)

1. Click `Advance` again to align the component.

    ![](img/aligned.webp)

1. We want to see if the part was aligned correctly. Click `Takeover Align` to adjust the alignment parameters.

    ![](img/takeover-align.webp)

1. You'll see the Align Takeover view. This shows the machine vision detection of the component, along with vision adjustment parameters, and the ability to manually align the component. You can see from the vision image, the purple box is not hugging the component, but instead the nozzle. We'll adjust Light Sensitivity and retry until we get a good part detection, and the box is hugging the component's outline, then click `Confirm Aligned`, and again click `Advance`.

    ![](img/takeover-view.webp)

1. The part is then placed, and the placement is complete.

    ![](img/finished-placement.webp)

1. Before clicking `Resume` and letting it run autonomously, you can set breakpoints in the job. Breakpoints pause at a certain point throughout the job, and they can be set very specifically.

    ![](img/flight-breakpoints.webp)

1. For any given placement in a job, you can have Lighthouse pause after feed, pause after pick, or pause after align. This is useful when running a job for the first time, and having Lighthouse wait for your input if vision detected the part correctly before populating the rest.

    ![](img/pause-after-feed.webp)
    ![](img/pause-after-pick.webp)
    ![](img/pause-after-align.webp)

1. Just click the icon for a Placement's row to set the breakpoint.

    ![](img/showing-breakpoint-use.webp)

