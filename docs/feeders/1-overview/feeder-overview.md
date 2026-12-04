# Overview

The LumenPnP Feeder is an open source SMT component tape feeder that can reliably feed components as small as 0402. It is designed to work with a LumenPnP Pick and Place Machine, but can mount onto any 20mm X 20mm v-slot extrusion. The source can be found [here](https://github.com/opulo-inc/feeder).

![hero image of feeder8](img/all-feeders-full-size.webp){style="display:block;width:50%;margin:20px auto;"}

The feeder uses the open source [Photon feeder controller firmware](https://github.com/photonfirmware/photon), and talks the Photon protocol over RS-485 to any Marlin host with RS-485 support.

There are **50 Feeder Slots** on the LumenPnP. 8mm and 12mm feeders take up one slot, and 16mm and 24mm feeders take up two slots. You can fit up to 50x 8mm or 12mm Feeders on the front and back rail of your LumenPnP when using the stock two build plates.

![2 plates with 50 feeders](img/v4.2-2x-plate-layout.webp){style="display:block;width:50%;margin:20px auto;"}

If you'd like to add a third build plate, you can fit 25x 8mm or 12mm Feeders on the front rail of your LumenPnP.

![3 plates with 25 feeders](img/v4.2-3x-plate-layout.webp){style="display:block;width:50%;margin:20px auto;"}

### Feeder Buttons

=== "Feeding"
    Tapping the forward button will make the feeder feed forward 2mm. Tapping the backward button makes the feeder feed backwards 2mm.

    ![gif of feeding tape](img/feeding.webp)

=== "Driving Tape"
    Pressing and holding the forward or backward button will drive the tape at full speed.

    ![driving tape](img/drive.webp)

=== "Changing Modes"
    Pressing and holding both buttons at the same time will toggle between driving tape with long presses, and peeling film with long presses. This is indicated by the inicator light flashing: gold for peel mode, and blue for drive mode.

    ![press and hold both buttons, blue light](img/change-modes.webp)

=== "Peeling Film"
    When in Peel mode, press and hold the forward and backwards buttons to peel or unpeel film.

    ![press hold forward, peel film](img/peel.webp)

=== "Changing Drive Modes"
    Double tap the forward button to toggle between `Precise` and `Power` drive modes (Red for `Precise` and Green for `Power`). `Precise` mode will feed as precisely as possible, but will take a bit longer. Feeders are set to this by default. If a feed operation times out due to lack of power, the feeder will automatically swith to `Power` mode and retry. Double pressing the forward button just manually toggles between these modes.

    ![double press forward, toggle drive mode](img/change-drive-mode.webp)

??? note "v1 Feeders"

    ## v1 Feeders

    The first version of feeders had a different design:

    ### Parts of the Feeder

    === "Pick Window"
        ![Pick Window](img/pick-window.webp)

    === "Buttons"
        ![Buttons](img/buttons.webp)

    === "Status Light"
        ![Status Light](img/indicator-light.webp)

    === "Peel Gears"
        ![Peel Gears](img/peel-gears.webp)

    === "Release Lever"
        ![Release Lever](img/locking-arm.webp)

    ### Feeder Buttons

    === "Feeding"
        Tapping the forward button will make the feeder feed forward 2mm. Tapping the backward button makes the feeder feed backwards 2mm.

        ![gif of tapping forward button, feeding tape](img/feed-forward.webp)
        ![gif of tapping backwards button, feeding tape](img/feed-backward.webp)

    === "Driving Tape"
        Pressing and holding the forward or backward button will drive the tape at full speed.

        ![press hold forward, tape drives forward](img/drive-forward.webp)
        ![press hold backward, tape drives backward](img/drive-backward.webp)

    === "Changing Drive Mode"
        Pressing and holding both buttons at the same time will toggle between driving tape with long presses, and peeling film with long presses. This is indicated by the inicator light flashing: gold for peel mode, and blue for drive mode.

        ![press and hold both buttons, blue light](img/change-modes.webp)

    === "Peeling Film"
        When in Peel mode, press and hold the forward and backwards buttons to peel or unpeel film.

        ![press hold forward, peel film](img/peel.webp)
        ![press hold backward, unpeel film](img/unpeel.webp)


## Help

If you get stuck, please don't hesitate to use our [support form](https://opulo.io/pages/contact-support)!

## Next steps

Before using the feeders, you'll jump ahead to [mounting feeders](../4-mounting/mounting.md).
