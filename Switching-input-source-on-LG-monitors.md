This page summarizes what has been learned about switching input on recent LG monitors. These recent monitors no longer support channel switching via the standard setvcp methods.

Some of these monitors might support an alternative and non-standard channel to switch the input, namely the service/factory/manufacturer sidechannel "DDC2AB" (0x50 instead of 0x51). This was discovered by [@shinyquagsire23](https://github.com/shinyquagsire23). Newer versions of ddcutil have the `--i2c-source-addr` option to make use of this sidechannel.

An example usage is: `ddcutil -d 1 setvcp xF4 x0090 --i2c-source-addr=x50 --noverify`
The `--noverify` seems required because the setvcp command on these channels do not report back if the channel switch succeeded.

## Theoretically supported
The following monitors are potentially supported with this side channel based on information from the firmware, but require verification: GP850, QP750, GP950, WP950C, QP88D, UL550/500, GP750, 28MQ780, UP850, GP950, UN880, GQ850, UQ85R, WQ75C, WQ60C, WQ95C, UP600, UQ85R again

Explicitly unsupported monitors (according to LG itself): GP850, UQ750, GQ900

Side channel ids:
* x50: Input switching
* x51: PBP controls

Side channel commands:
* xD7: Activate PBP 0xD7
* xF4: Switch input

Side channel PBP values:
* PBP_NONE = 0x1
* PBP_LR_UNK2 = 0x2
* PBP_LR_66_33 = 0x3
* PBP_LR_50_50 = 0x5

Side channel input switch values:
* MONITOR_AUTO = 0x0
* MONITOR_DP1 = 0xD0
* MONITOR_DP2 = 0xD1
* MONITOR_DP3 = 0xD2
* MONITOR_USB_C = 0xD2
* MONITOR_HDMI1 = 0x90
* MONITOR_HDMI2 = 0x91

Sources:
* https://github.com/rockowitz/ddcutil/issues/100#issuecomment-1444483801
* https://gist.github.com/shinyquagsire23/f6b2adef253c6c3ab557a4852bf3abad

## Test results 

* 27BN88Q-B, confirmed by [@bansheerubber](https://github.com/bansheerubber)
  * x90 = HDMI 1
  * xD0 = DisplayPort

* 27UK500-B, confirmed by [@francis36012](https://github.com/francis36012)
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort

* 27UL550-W, confirmed by [@titou10titou10](https://github.com/titou10titou10)
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort

* 27UN850-WY, confirmed by [@ccrxf](https://github.com/ccrxf)
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort
  * xD1 = USB-C

* 27UN850-W, confirmed by [@pmfournier](https://github.com/pmfournier)

* 27UP850-W, confirmed by [@Prototyped](https://github.com/Prototyped)
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort
  * xD1 = USB Type C (DisplayPort alt-mode)

* 27UP85NP-W, confirmed by [edror12](https://github.com/edror12)
  * xD0 = DisplayPort (DisplayPort alt-mode)
  * xD1 = USB Type C (DisplayPort alt-mode)

* 27US500-W, confirmed by [@Fidelxyz](https://github.com/fidelxyz)
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort

* 29UM69G, confirmed by [@jonpas](https://github.com/jonpas)
  * x90 = HDMI (no HDMI2 on this model)
  * xC0 = Display Port (no DP2 on this model)
  * xE0 = USB-C

* 29WN600, confirmed by [@iamSlightlyWind](https://github.com/iamSlightlyWind)
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort

* 29U531A, confirmed by [@tinkererkzy](https://github.com/tinkererkzy)
  * x90 = HDMI
  * xD0 = DP
  * xD1 = USB-C

* 32GP750-B, confirmed by [@chris-pcguy](https://github.com/chris-pcguy)
  * x90 = HDMI1
  * x91 = HDMI2
  * xd0 = DP1

* 32GP850-B, confirmed by [@erenard](https://github.com/erenard)
  * x90 = HDMI1
  * x91 = HDMI2
  * xd0 = DP1

* 32QN650-B, confirmed by [@agspoon](https://github.com/agspoon)

* 32UD99-W, confirmed by [@andrewgodman](https://github.com/andrewgodman)
  * x90 = HDMI1
  * x91 = HDMI2
  * xE0 = Display Port (there's no DP2 on this model)
  * xC0 = USB-C

* 34WN750-B, confirmed by [@permezel](https://github.com/permezel)
  * x90 = HDMI1
  * x91 = HDMI2
  * xd0 = DP1

* 34WN80C-B, confirmed by [@nicklan](https://github.com/nicklan)

* 38BR85QC, confirmed by [@uqs](https://github.com/uqs)
  * x90 = HDMI1
  * x91 = HDMI2
  * xd0 = DP1
  * xd1 = USB-C

* 40U990A-W, confirmed by [@titou10titou10](https://github.com/titou10titou10)
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort

* 40WP95C-W, confirmed by [@fblaese](https://github.com/fblaese)
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort
  * xD1 = USB Type C / Thunderbolt

* 43UN700-B, [@benjamingwynn](https://github.com/benjamingwynn) was not able to confirm 

* 45GX950A-B, confirmed by [@tyvsmith](https://github.com/tyvsmith)
  * PBP_NONE = 0x1
  * PBP_LR_50_50 = 0x5  
  * x90 = HDMI 1
  * x91 = HDMI 2
  * xD0 = DisplayPort
  * xD1 = USB Type C / Thunderbolt
  <br>Note: PBP Commands use address 0x50 not the 0x51 used for input switching (@MGRuiz 4NOV26)

* 29WL500-B, confirmed by [@penaz91](https://github.com/penaz91)
  * x90 = HDMI1
  * x91 = HDMI2