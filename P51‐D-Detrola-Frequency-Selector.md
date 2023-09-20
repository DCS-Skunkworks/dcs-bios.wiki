For more details on how to find information see [P51‐D Generator Disconnect Switch](https://github.com/DCS-Skunkworks/dcs-bios/wiki/P51%E2%80%90D-Generator-Disconnect-Switch) first.

The frequency selector is a dial. The lua entry looks like this :

![detrola_lua_entry](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/bface06c-e5cd-436c-9be3-8816c8621f40)

 
![detrola_selector](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/f5582738-2fe0-4911-bd78-151b4e25ead2)


![detrola_argument_arg_window](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/57dd98c1-cb42-4d30-85a9-35a736a4c0b4)

The control's ```argument_id``` is ```137```.

Searching for that we find this entry in ```clickabledata.lua``` :

![clickabldata_lua](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/6c76e12e-9e1e-427c-b48d-32f91a0f5f84)

Using same techniques as with the [P51‐D Generator Disconnect Switch](https://github.com/DCS-Skunkworks/dcs-bios/wiki/P51%E2%80%90D-Generator-Disconnect-Switch) we find that :
* ```argument_id``` is ```137```
* ```device category ID``` is ```26```
* ```command ID``` is ```3004```

An electrical control like this with a free range of motion between minimum and maximum is usually defined with ```definePotentiometer```.
What we need now is to find the range for this dial.

![detrola_lua_entry](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/1e0293d3-7b49-4b1b-bfc1-ad146b028f77)

The first values to try with a new control are ```{0,1}```. This doesn't work for all however and you need to figure out the limits by trial and error. Use [CTRL Ref](https://github.com/DCS-Skunkworks/dcs-bios/wiki/DCS-BIOS-Control-Reference-Page) to see that the cockpit control moves to both ends of the range. If not then adjust either lower or higher value or both.