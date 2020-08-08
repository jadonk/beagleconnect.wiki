This will be in reverse chronological order

# Rev A

## Concept
Revision A of the BeagleConnect (BC), formerly BeagleDust started in June of 2019. We decided to integrate a battery directly into the unit. To save size, it was a single AA battery, though we considered other options like two AAAA batteries. Li-Ion was out of the question because of shipping restrictions. The overall design would use the cc1352r, which is still being used as of Rev C, and would need to accommodate two Click headers. Due to the various other inputs to the design (USB, 2mm JST for a sold-separately li-ion battery), the circuit had a range of boost, buck and ideal diode converters to allow for each input to power the device, while not interfering with the other power inputs. The boost regulator would also allow powering the 5V output to the Click header, which is part of the standard. 

## Issues and findings
* Battery pads were not sized properly for a AAA battery
* 
