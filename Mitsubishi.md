

<a name="mitsubishi_rdt232wlm"></a>
### Mitsubishi RDT232WLM

VCP Version: 2.1  
Controller manufacturer and model: unreported (VCP feature code C8 unsupported)  
Firmware version: unreported (VCP feature code C9 unsupported)  
Manufacture year:  2010  


DDC/CI communication works for DVI connector.  Does not work on HDMI connector. 

DDC/CI communication requires signficant number of retries, and occasionaly fails because of the maximum
number of retries is exceeded.

Features x0B and X0C are not listed in the capabilities string.  The monitor replies
to getvcp requests for these features.
The response to feature X0B (color temperature increment) is 50 degrees Kelvin, which is reasonable. 
The response to feature X0C (number of color temperature increments) is 0, resulting in a temperature 
of 3000 degrees Kelvin, which is nonsensical.

Responds to getvcp for feature xA8, which  is not defined in the MCCS specification.
