# Job Validation

---

Before running the job, you'll want to test and tune your default bottom vision pipeline, which uses the bottom camera to align components for more accurate placement.

If you are using an older vision pipeline that does not have the four vision parameter slider bars, please reach out to support for a script that will automatically install it.

---

## Test Bottom Vision

1. **Pick a component**.
    * In the **Feeders tab**, select the feeder and click the `Feed and pick` button as seen in the photo below. This will have the machine pick a resistor.
     ![pick a component](images/job-pick-part.webp)
<br/><br/>

1. **Test alignment**.
    * Switch to the **Parts tab**, select the part you just picked. Go to the **Bottom Vision Settings** tab and click the "**Test Alignment**" button.<br/><br/>
     ![test bottom vision](images/job-test-alignment-button.webp)
<br/><br/>

1. **Verify the bottom vision output**.
    * Watch the bottom camera feed. A red rectangle will try and outline the components footprint (package)
    * When it is correct, it should outline the component perfectly before disappearing once the part has been checked.
     ![good bottom vision output](images/job-vision-tuning-1.webp)
    * If the rectangle is not accurately outlining your component, like in the image below, there are tools in the next step to help make it easy to tune.
     ![bad bottom vision output](images/job-bad-vision-outline.webp)
<br/><br/>

1. **Understanding the Vision Parameter Sliders and what they do**.
    * Above the Test Alignment button, there are **four vision parameter sliders** that can be adjusted to help with outlining your part correctly. (Only two are shwon in the reference images on this guide, but you will see all four. The images will be updated soon.)
         ![bottom vision parameter sliders](images/job-vision-parameter-sliders.webp)
         - **Threshold**: This controls how the vision pipeline separates the component from the background based on brightness. Keep the default threshold at a value that works well for most components. If a particular component requires a different threshold for reliable detection, we can specialize a package's vision pipeline so the adjustment benefits all parts assigned to that package without affecting the other packages.
         - **Min. Detail Size**: This sets the minimum area a detected feature must have to be considered by the vision pipeline. Increasing this value helps filter out small reflections, noise, and unwanted details. Keep this value low in the default vision pipeline to avoid filtering out smaller components.
         - **Max Detail Size**: This sets the maximum area a detected feature can have to be considered by the vision pipeline. Decreasing this value helps filter out unwanted features that are larger than the component. Keep this value high in the default vision pipeline to accommodate larger components.
         - **Mask Diameter**: This controls the size of a circular mask that excludes all unwanted background artifacts, such as other light sources. Keep this value large for the default vision pipeline to avoid cropping larger components. For smaller components, you can go to the Packages tab and specialize the package's vision pipeline. That is where you can adjust the mask diameter as needed for a specific package footprint rather than editing the default pipeline like we are currently about to do.

             ![adjusting the threshold slider](images/job-adjust-circle-mask.webp)
<br/><br/>

1. **Fine-tune bottom vision threshold**.
    * We're going to focus on the Threshold slider. Slide it toward the right side to see it actively showing you what it is picking up in the vision pipeline. Keep adjusting it until only the part outline is highlighted in red rectangle.
     ![adjusting the threshold slider](images/job-adjust-threshold.webp)
    * Fine tune the outline to get rid of small artifacts on the edge of the outlined part.
     ![fine tuning the threshold slider](images/job-fine-tune-threshold.webp)
<br/><br/>

1. **Discard component**.
    * Once part identification is confirmed to be working, switch to the **Special Tab** in the **Machine Controls** pane.<br/><br/>
    * Click the **Discard button** to instruct the LumenPnP to discard the picked component.<br/><br/>
     ![Switch to the special tab](../../preflight/establish-connection/images/machine-controls-special-tab.webp)
<br/><br/>

1. **Specialize a vision pipeline for specific part or package**.
    * We've just finished adjusting the default vision pipeline. To specialize the vision pipeline for a specific part or package, you must click on the Specialize button on the respective page.
     ![specialize bottom vision output](images/job-specialize-part.webp)
    * Any adjustments made to the default vision pipeline affect all parts that use it. Specializing a vision pipeline allows you to make adjustments for a specific part or package without affecting others.
         - **Specialize a "Package's" Vision Pipeline**: This applies adjustments to all parts assigned to that package. For example, if you adjust the Mask Diameter for an 0603 package, all parts using that package will benefit from the adjustment.
         - **Specialize a "Part's" Vision Pipeline**: This applies adjustments only to that specific part. For example, an 0603 resistor with gold contacts may require a different threshold than other 0603 resistors, even though they share the same package.
    * Whenever possible, if you are going to specialize, do so at the package level. Only specialize at the part level when a specific part requires unique vision settings.
<br/><br/>

---

## Step Through the Job

1. **Final fiducial scan**.
    * Go back to the **Job tab** and run a **fiducial scan** one more time before we start placing our first parts.
     ![Final fiducial scan](images/job-final-fiducial-check.webp)<br/><br/>
    * To confirm the fiducial scan went well, call the camera to placement R1.
     ![Check a placement for accuracy](images/job-confirm-r1-w-top-cam.webp)<br/><br/>

1. **Start Placing Components**.
    * Note: If you don't want to manually run the Fiducial check before every job, ensure the `Check Fids?` box in the `Job` tab is checked. This will automatically run the fiducial check at the start of each job.
    * Start by stepping through the job one command at a time. This is the safest way to start.
    * Click the **yellow Play icon**, ![yellow Play icon](images/yellow-play-icon.webp) located to the right of the green Play icon, to proceed through the job one step at a time.
    * The LumenPnP will pick a component and wait.
     ![pick a part](images/job-step-through-pick-part.webp)<br/><br/>
    * If both the N08 and N045 nozzle tips are selected as compatible for this package, clicking the yellow Play icon again will allow the second nozzle to pick another component. This is because they are both compatible with the 0603 package.
     ![pick a second part](images/job-step-through-pick-second-part.webp)<br/><br/>
    * Click the yellow Play icon again. The component will be scanned by the bottom camera, using the vision pipeline you just tuned.
    * Confirm that the red rectangle accurately outlines the component.
     ![inspect the first part](images/job-step-through-inspect-first-part.webp)<br/><br/>
    * Click the yellow Play icon again to repeat this for the second nozzle. Confirm the red line is accurately outlining the component.
     ![inspect the second part](images/job-step-through-inspect-second-part.webp)<br/><br/>
    * Clicking the yellow Play icon again will place the first component onto the PCB. Carefully observe the placement and watch for any abnormalities, such as the component being dropped rather then placed directly onto the board. This could indicate the board z-height or part height is incorrect.
     ![place the first part](images/job-step-through-place-first-part.webp)<br/><br/>
    * If the first component was placed correctly, click the yellow Play icon again to place the second component.
    * Observe the placement of second component as well. If desired, feel free to step through a couple more cycles to confirm that everything is working as intended.
     ![place the second part](images/job-step-through-place-second-part.webp)<br/><br/>
    * Once you see that it has placed the parts accurately, you can feel comfortable pressing the green play button to let it start placing components onto the FTP validation board.
     ![play through the job](images/job-play-through.webp)

---

You have officially calibrated and validated your LumenPnP! Congratulations!

---

## Next Steps

* With your feeder configured and the first few components placed successfully, **congratulations**, your LumenPnP is now operational! If placements appear accurate, you’re ready to continue populating your board if you wish.
* When you set up your own board, remember to always run a fiducial check and test the placements by calling the top camera to different positions on your board and making sure they look accurate.
* Before starting a job, and consider stepping through the first placements to make sure everything looks accurate.
* If components are not picking correctly or placing properly, proceed to the [debugging guide](../../../v4/debugging/index.md) to refine your calibration. Debugging will help you diagnose what is needing fine-tuned and walk you through fixing other key parameters to ensure consistent and reliable placements.

<div class="openpnp-next" markdown>

**Next is Setting Up Your Automated Feeders**

<a href="https://docs.opulo.io/feeders/1-overview/feeder-overview/" class="next-step">Set up your automated feeders →</a>

</div>

---

For more details of what makes up your vision pipeline: [part identification pipeline](../../../v4/vision-pipeline-adjustment/5-part-identification-pipeline.md) <br/><br/>