### BenQ  GW2480

VCP Version: 2.1  
Manufacture year: 2018

Brightness and possibly other color related features are disabled when
Dynamic Contrast Range (DCR) is enabled (using OSD).


### BenQ XL2411Z

VCP version:  2.2
  
Manufacture year: 2013

Responds to VCP feature x60 (Input Source) even though this is not documented in the capabilities string.

### Benq PD2700U

VCP version: 2.2

Manufacture year: 2018

Inputs can be switched using VCP feature x60 (PC connected to not active output can make itself active). Has BenQ "Gen 1" KVM (where display and USB ports are controlled independently). Built-in KVM status can be read using VCP 0xE4 (values 02/03 for different USB ports). Monitor accepts write to 0xE4, but such write confuses it. It don't switch internal KVM. After write it's needed to switch output two times using built-in OSD/hotkey to make switching from OSD work again.