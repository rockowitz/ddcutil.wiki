This page a location where **ddcutil** community members can consolidate what has been learned about specific monitors.  It is intended to replace website page [Notes on Specific Monitors](https://www.ddcutil.com/monitor_notes).

# [[Apple]]

# [[Asus]]

# [[Benq]]

# Dell

## Dell 2209WAf with i915

As reported by Maciej Wojcik: 

When used together with an Intel GPU, the source code of `i915` module needs to be modified to reduce the speed of I2C from 100 kHz to 50 kHz.

It is of course highly impractical to build own kernel for this purpose, but the communication fails with the default speed.

For details: see https://github.com/rockowitz/ddcutil/issues/424


## Dell U2723QE

As reported by user @rnwst: 

ddcutil didn't recognize my second display, which was the second/last display in a USB-C MST setup. The first display is a Dell U2723QE. This was despite my user having read-write permissions for all i2c devices, and the i2c-dev kernel module being loaded.

The solution turned out to be a setting in the OSD menu of the Dell U2723QE. 'Display' -> 'Multi-Monitor Sync' was turned on. Once it was turned off, everything worked correctly.

# Samsung

## Samsung Odyssey G7

Monitor supports DDC via HDMI and both DisplayPorts. Unfortunately, the protocol doesn't allow you to properly switch between DP1 and DP2  - probably due to custom PIP mechanisms.

## Samsung CRG9, G9 and G9 Neo

Do not implement DDC/CI on DisplayPort inputs, only on HDMI.  See webpage [Notes on Specific Monitors](http://www.ddcutil.com/monitor_notes/#samsung-lc49g95t-odyssey-g9) and this [reddit post](https://www.reddit.com/r/ultrawidemasterrace/comments/za2e2e/owners_of_a_samsung_odyssey_ultrawides_unite_we/).

## Samsung LS32A70

Feature x60 (Input Source) actual values: 

Port         | Feature value
-------------|--------------
HDMI         | x05
DisplayPort  | setvcp requires x06, but getvcp reports x0f

MCCS (VCP) version reported: 

Source        | Version
--------------|---------------
capabilities string | 2.2
feature xdf         | 2.2

Reported by user @ehdoyle 