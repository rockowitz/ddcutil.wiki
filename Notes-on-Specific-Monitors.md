This page a location where **ddcutil** community members can consolidate what has been learned about specific monitors.  It is intended to replace website page [Notes on Specific Monitors](https://www.ddcutil.com/monitor_notes).

# Dell

## Dell U2723QE

As reported by user @rnwst: 

ddcutil didn't recognize my second display, which was the second/last display in a USB-C MST setup. The first display is a Dell U2723QE. This was despite my user having read-write permissions for all i2c devices, and the i2c-dev kernel module being loaded.

The solution turned out to be a setting in the OSD menu of the Dell U2723QE. 'Display' -> 'Multi-Monitor Sync' was turned on. Once it was turned off, everything worked correctly.

