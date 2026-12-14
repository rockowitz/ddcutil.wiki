### LG 22MP48D-P

VCP Version: 2.1  
Manufacture year: 2016  
Controller manufacturer and model: MStar  
Firmware version: 5.0  

Features x0B and x0C are supported.  Calculated color temperature = 6500 degrees Kelvin.

EDID model name is generic "LG IPS FULLHD"

Never sets the Unsupported Feature bit in replying to a GETVCP request for an unsupported feature. 
Instead retuns a success response with all response bytes = 0. 

### LG 22MP55

ASCII serial number is missing.

### LG 23EA73

Never sets the Unsupported Feature bit in replying to a GETVCP request for an unsupported feature. 
Instead retuns a success response with all response bytes = 0. 

### LG 27GN7

ASCII serial number is missing.

### LG 27MU67

VCP Version:             2.1  
Manufacture year:        2015  
Controller manufacturer: Mstar  
Controller model:        mh=x00, ml=xff, sh=x00  
Firmware version:         3.7

Features X0B and X0C are not supported.  Cannot calculate color temperature.

No serial number in EDID.

When brightness (VCP feature x10) is changed, it reverts to the original value after approximately 1 second.
The same behavior is seen on Windows using ClickMonitorDDC and softMCCS, so this is clearly a monitor issue.
This problem is not observed for other features.

### LG 27MD5KL UltraFine

VCP Version: 2.2 (from the capabilities string)  
Manufacture year: 2020  
Controller manufacturer:  unknown (feature xc8 unsupported)  
Controller version:  unknown (feature xc8 unsupported)  
Firmware version: 3.4

The EDID model name is generic "LG UltraFine".

This 5K monitor appears to have been built with only Macs in mind. It has no buttons, and no on screen display (OSD).

Despite an extensive list of features in the capabilities string, **getvcp** for most returns with the unsupported feature
bit set in the response packet.  The only features in the capabilities string that can be read using **getvcp** are: 
0x10 (brightness),  xFD (manufacturer reserved), xFF (manufacturer reserved).
In particular, **getvcp** of feature xDF (VCP version) fails.  Per the MCCS specification, this 
feature must be supported as of MCCS 2.0. 

The following features unknown to MCCS are not listed in the capabilities string, but return a value for
**getvcp**: xD1, xD3,  xD5, xDD

This monitor also supports USB access to the Virtual Display Panel, but the only feature supported through this interface is 0x10 (brightness).

<a name="ig_29um69g"></a>
### LG 29UM69G

VCP Version:    2.1 
Manufacture year: 2019  
Controller manufacturer: RealTek  controller number: mh=0x00, ml=0xff, sh=0x00  
Firmware version: 3.24
EDID version: 1.3 

EDID model name is  "LG Ultrawide".  No ASCII "serial number".  (Binary serial number not checked)

Malformed capabilities string.  (The "cmds" segment is named "UM69cmds")

      Values (  parsed):
         0f: DisplayPort-1
         10: DisplayPort-2
         11: HDMI-1

         Has 1 HDMI, 1 DisplayPort, 1 USB-C Alt DP

Users report that it does not support DDC on the DisplayPort input.  (See issue [LG 29UM69G fails switching input](https://github.com/rockowitz/ddcutil/issues/100)) on github. 

Github user mbastian resported: 

> After more than four months of back and forth with German support I've got this:

> Our Korean software development takes note of reports of this kind, but this does not lead to customer feedback.
> Wwe do not see any need for further action here.

> At first they where denying that DDC was even supported, when I've pointed them to the manual and spec sheet then they insisted that it only applied to the OSD.
> Finally they escalated it.
> I've explained in detail what my problem is, asked if there is a firmware update or an undocumented ddc feature.... and all I got is a not very nice "Don't bother us again!"

And Github user AndyKassell reported this response from LG tech support:

> We have had a response from our Technical Team and they have advised that our monitors do not support DDC-CI officially. Some models are able to issue some commands such as brightness, contrast etc, but if there are issues with this, it would not be considered a fault as it is not guaranteed to work. I apologise for any frustration this causes. 

### LG 27BN88U  27UL850  27GN950-B 29UM69G 34Wk500-P 34WN80C-B 34UM88P 38WN95C

Users of all these recent LG displays report similar problems with VCP feature X60 (Input Source).
***getvcp 60*** always returns x00, which is not a valid value. 
***setvcp 60*** flashes the screen, sometimes opens the OSD, never sets the value


### LG 27UD88  29UMS7P

Users report this monitors do support featrue x60 


### LG HDR 4K

No model name string in EDID.  The binary model number is set (x7702 = 30471) 

No ASCII serial number in EDID.  Binary serial number is present

VCP version:   2.1   
Controller manufacturer:  MStar (sl=x05)  
Controller Model: mh=x0, ml=xff, sh=x00  
Firmware version:      3.4  
Manufacture year:      2019

Properly sets the Unsupport VCP Code bit in a GETVCP response.


### LG 32BN67U-B

```
Model: LG HDR 4K
Product code: 30544  (0x7750)
Serial number: [present]
Binary serial number: [present]
Manufacture year: [present]
EDID version: 1.4
VCP version: 2.1
Controller mfg: RealTek
Firmware version: 3.6
Monitor uses invalid feature flag in DDC reply packet to indicate unsupported feature.
```

Specific model name not present in EDID.

For the "Black Stabilizer" (0xF9) feature, you need to `setvcp` a value normalized to the range 0 to 20 (inclusive). Values outside of that range seem to have no effect (not exhaustively checked, though). If successful, you will `getvcp` the same value multiplied by 5 which is also the value displayed in the monitor's OSD. Example:

```
$ ddcutil -t setvcp 0xF9 10 && ddcutil -t getvcp VCP F9 
VCP F9 CNC x00 xff x00 x32
```


### LG Ultrawide

VCP version:  2.1   
Controller manufacturer and model:  STK  
Firmware version:  0.1  
Manufacture year:  2014  

Feature codes are not separated by blanks in the vcp() section of the capabilities string.

No serial number in the EDID.

When responding to a Get VCP Feature request, the monitor never sets sets the Result Code field of the VCP Feature Reply to Unsupported VCP Code.
Instead, it always reports No Error.  
For unsupported VCP codes, all bytes in the response (MH, ML, SH, SL) are set to x00.

### LG 49U950A-W
Advertised as '49" LG UltraWide Dual QHD (5.120 x 1.440) Curved Nano-IPS-Display PC Monitor'.

It has different product codes depending on what input is used:
- HDMI: 0x785C (30812)
- DisplayPort: 0x785D (30813)
- USB-C: 0x785E (30814)

```
Mfg id:               GSM - LG Electronics
Model:                LG ULTRAWIDE
Product code:         30813  (0x785d)
Serial number:        [present]
Binary serial number: [present]
Manufacture year:     2026,  Week: 8
VCP version:         2.1
```

It is possible to control most of the settings with ddcutil:
- Adaptive sync
- Color temperature preset
- Gamma preset
- OSD lock
- PBP/PIP - Picture-By-Picture and Picture-In-Picture
- Picture mode

PBP: Only some of the values can be set: Fullscreen, 66/33 and 50/50. 33/66 and PiP can't be set via DDC.
```
# Fullscreen
ddcutil setvcp 0xD7 1

# PBP 66/33
ddcutil setvcp 0xD7 3

# PBP 50/50
ddcutil setvcp 0xD7 5
```

I've documented all my findings at https://cweiske.de/protocols/lg-49U950A-W.htm

[UDF .mccs](https://www.ddcutil.com/udf/) files:
- [GSM-LG_ULTRAWIDE-30812.mccs.txt](https://github.com/user-attachments/files/36309368/GSM-LG_ULTRAWIDE-30812.mccs.txt)
- [GSM-LG_ULTRAWIDE-30813.mccs.txt](https://github.com/user-attachments/files/36309369/GSM-LG_ULTRAWIDE-30813.mccs.txt)
- [GSM-LG_ULTRAWIDE-30814.mccs.txt](https://github.com/user-attachments/files/36309371/GSM-LG_ULTRAWIDE-30814.mccs.txt)
