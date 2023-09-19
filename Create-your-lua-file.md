* Create your *.lua file in folder ```Scripts\DCS-BIOS\lib\modules\aircraft_modules\```.
* Open up an existing lua and use it as an example.

We will use P-51D as an example :

![p51_module_header](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/7d439fad-bdca-41f8-80f0-7de9ff05c766)

* ```P-51D``` is the DCS-BIOS Module Name
* The ```0x5000``` is the base address for this module, this must not collide with other modules
* ```"P-51D", "TF-51D", "P-51D-30-NA"``` are all the DCS airplanes that DCS-BIOS should use this module with. These are only variants of the P-51D and thus have common controls. By keeping them all in one DCS-BIOS module it is easier to maintain.