### Asus MG279

The capabilities string is malformed.

### Asus PG329Q

VCP version 2.2
Controller Manufacturer: Novatek
Firmware version: 0.36
Manufacture year: 2020

The EDID contains neither an ASCII nor a binary serial number.

### Asus ROG PG279Q

VCP version:  2.2   
Controller Manufacturer:   manufacturer defined controller   
Controller Model:     
Firmware version: 5.57, 5.59
Maufacture year:  2017, 2018

Does not support VCP codes x0B and X0C. 

Does not support feature x60 - Input Source

Does not respond to getvcp of unsupported VCP codes by setting the unsupported feature flag in the GETVCP
response. Requests for unsupported features return garbage bytes, the requests fail by exceeding retries.

The output of the ***capabilities*** command does appear to accurately report which features are supported.

### Asus VE247

VCP version:  2.0   
Controller Manufacturer:   RealTek  
Controller Model: mh=x00, ml=x24, sh=x82     
Firmware version: 2.0   
Maufacture year:  2010

Responds to unknown VCP codes using the DDC NULL message instead of setting the ***Unsupported VCP code*** bit in the GETVCP response.

Sensible responses to VCP codes x0B and x0C. 

### Asus VS248

The value of feature x60 (Input Source) can be changed only from the currently active input.
