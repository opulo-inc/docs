# Mounting Feeders

A feeder can be mounted on your LumenPnP with one smooth motion.

![mounting a feeder](img/mounting-v2.webp)

Feeders can be added and removed between already mounted feeders.

![](img/2u-mounting.webp)

!!! note "A Bit of Force is OK"
      It can take a bit of force to mount your feeder, especially the first few times as the fit breaks in. As long as you are aligned correctly, you can put a bit of force into mounting the feeder.

!!! note "Powder on the Rail"
    You might notice that a small amount of dust or powder develops on your machine's feeder rail. This is totally ok. The feeder prints are designed to be just a little undersized, so that they wear in to exactly the right fit over a few insertion cycles. Brush any powder away and continue use as normal.

    ![powder on the rail](img/powder-on-rail.webp)

!!! warning "Touching the staging plate"

      The design of v2 feeders requires them to stick out a bit farther forward than the 8mm and 12mm versions. On most machines, there will still be a bit of clearance between the nose of the feeder and the staging plate. If you notice that they are touching when the feeder is fully mounted, it is highly recommended that you move your staging plates back 5mm to provide proper clearance. **You will need to redo OpenPnP calibration if you move your staging plate.**
      
      **If you bought a LumenPnP v4.2 or later, you've already mounted your plates at the correct distance.**

      ![feeder touching the staging plate](img/touching.webp)
      ![feeder ok distance](img/2u-correct-gap.webp)

      This extension is required because of the requirements of the EIA-481-F taping standard that is used by the electronics industry. Wider tape has a different exit path curvature requirement, and requires the feeder to extend out a bit farther to accommodate it.

??? note "v1 Feeders"
    v1 Feeders have a couple extra components that help facilitate feeding.

    ## (8mm) Installing Spool Arm

    8mm feeders come with a spool arm that holds a standard 7" spool of components directly on the feeder.

    1. Grab a spool arm and thimble.
      ![spool arm and thimble](img/spool-parts.webp)

    2. Insert the V-shaped side of the thimble into the spool arm as shown, so that the thimble and the block feature on the other end of the arm are on the same side. Make sure that the flat side of the thimble is facing the rest of the arm when inserting.
      ![inserting thimble into spool arm](img/thimble-inserted.webp)
      ![inserting thimble into spool arm](img/thimble-inserted-back.webp)

    3. Rotate the thimble 90 degrees so that the flat side is facing downwards, as shown below.
      ![rotating the thimble 90 degrees](img/thimble-rotate.webp)
      ![rotating the thimble 90 degrees](img/thimble-rotate-back.webp)

    4. The spool arm should look like the image below.
      ![assembled spool arm](img/spool-assembled-1.webp)
      ![assembled spool arm](img/spool-assembled-2.webp)
      ![assembled spool arm](img/spool-assembled-3.webp)

    5. Use a 2.0mm hex wrench to unscrew the countersunk screw in the spool slot.
      ![Unscrewing the Spool Arm mount screw](img/IMG_2146.webp)

    6. Insert the spool arm upright, with the flat side of the arm facing the PCB.
      ![Inserting the Spool Arm](img/IMG_2147.webp)

    7. Replace the screw.
      ![Re-tightening the Spool Arm mount screw](img/IMG_2149.webp)

    ## (12mm) Installing Ramp

    Most spools for 12mm tape are wider than the LumenPnP Feeder, so they cannot be mounted to it. Instead, a ramp allows the tape to feed into the feeder from a floor-mounted spool.

    1. Use a 2.0mm hex wrench to unscrew the countersunk screw in the spool slot.
      ![Unscrewing the Spool Arm mount screw](img/IMG_2146.webp)

    2. Insert the ramp in the orientation shown, with the curve pointing to the tape opening.
      ![Inserting the Spool Arm](img/inserting-ramp.webp)

    3. Replace the screw.
      ![Re-tightening the Spool Arm mount screw](img/screwing-in-ramp.webp)

    ### 8mm and 12mm

    ![mounting feeder](img/mounting.webp)

    1. Hold your feeder at a 45 degree angle downwards.
      ![holding feeder at 45 degrees](img/IMG_2150.webp)

    2. Align the peg on the slot with the channel in the feeder.
      ![Channel in the feeder](img/alignment-slot.webp)
      ![Slot in the aluminum extrusion](img/IMG_2175.webp)
      ![Channel in the feeder aligned with aluminum extrusion](img/IMG_2156.webp)

    3. Ensure the that the feeder is hooked around the extrusion as shown in the image below.
      ![Hooking the feeder around the rear rail](img/IMG_2158.webp)

    4. Depress the locking arm.
      ![Depressing the locking arm](img/IMG_2159.webp)

    5. Pull down on the feeder until it pops into place.
      ![Dropping the Feeder into place](img/IMG_2161.webp)

    6. Release the lever arm. You may want to double-check that the spring finger contacts on the feeder are properly touching the metal pads on the slot until you get the hang of installing them.

    !!! danger "Powering on the LumenPnP with feeders already mounted"
         With old power supplies, you might find that plugging in your LumenPnP with many feeders already mounted prevents the machine from booting. This is a known issue due to high inrush current. If you're experiencing this issue, please [contact support](https://www.opulo.io/pages/contact-support) and we'll send you an updated power supply that solves this issue. All v3.1+ machines shipped with this updated power supply.

    !!! tip "Mounting inline with other feeders"

      If you're mounting a feeder inline with many others, reach under the spools to depress the lever arm, push forward to tip the feeder, then depress the lever from the top and remove.

      ![removing feeder inline](img/feeder-inline-remove-lever-low.webp){: style="width:80%;margin-left:0%;"}

      The feeder can also be mounted and removed without depressing the lever arm. If you're having trouble reaching the lever arm, try mounting and removing the feeder by pushing or pulling the spool arm as shown below.

      ![](img/feeder-inline-insert-low.webp){: style="width:80%;margin-left:0%;"}

      ![](img/feeder-inline-remove-low.webp){: style="width:80%;margin-left:0%;"}

## Next Steps

Next, you'll [configure your attached feeders in OpenPnP.](../5-openpnp-setup/feeder-openpnp-setup.md)
