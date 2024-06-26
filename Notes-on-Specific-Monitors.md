This page a location where **ddcutil** community members can consolidate what has been learned about specific monitors.  It is intended to replace website page [Notes on Specific Monitors](https://www.ddcutil.com/monitor_notes).

# [[Apple]]

# [[Asus]]

# [[Benq]]

# [[Dell]]

# [[Samsung]]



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