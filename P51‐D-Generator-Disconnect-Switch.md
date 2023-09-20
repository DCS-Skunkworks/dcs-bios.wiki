### We will take this control and see where the values comes from and what they mean

![p51_gen_lua_definition](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/675366a2-9dc4-4a89-b741-f47665135368)

The P-51D manual states that the disconnect switch is the left switch on the upper row.

![cockpit_switches_mw_screen](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/0c91282a-496a-47e8-a33b-b603446f6f6f)


* Now start ModelViewer2.exe.
* Open ```Cockpit_P-51D-25-NA.edm```


![p51_gen_arg_mw](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/ecec21ef-64f0-4178-80cd-3b416c731474)

When you place your cursor on the connector box for the generator you will see an ```argument_id``` pop up. In this case it is ```pnt_102```.


![p51_gen_arg_change_mw](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/bf6c5199-8ecb-4f66-9394-3d9b82c608cd)

You can now go to that argument in the ```Args``` window of model viewer and with the slider you can see that the control moves.
Now we have verified that ```102``` is the ```argument_id``` for the control.

Now we need the device category ID which we will find from several files.

Searching for ```ptn_102``` or ```102``` in the ```DCS World\Mods\aircraft\P-51D\Cockpit\Scripts\``` shows this entry in ```clickabledata.lua```.
![p51_gen_clickable_data_device](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/a409d5a5-a164-48ab-ab50-6d66acc3276c)

There the device category is listed. We need the actual ID which is a number. So opening ```devices.lua``` we find that this.
![p51_devices_list_get_highlighted](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/de248ef8-e3fc-45a3-8004-46a49482feba)

The device category ID is ```14```.

Now we need the ```command ID``` for the control. Going back to ```clickabledata.lua``` we have this piece of information.

![p51_gen_command](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/4fe7354f-c24a-4228-98bb-1b9ec01bcaad)

It is Button3 we are interested in. We find information about that in the ```command_defs.lua``` file. 

![p51_gen_command_def_lua](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/f398e1ca-a9dd-4396-a476-301d68c5c346)

You can see that commands starts at ```3000```, so for each button in the list you add ```1```. We can deduce that the ```command ID``` is ```3003```.

To summarize :
* ```102``` is the ```argument_id``` for the switch
* ```device category ID``` is ```14```
* ```command ID``` is ```3003```

Now you have enough information to create the control in DCS-BIOS.
What you need to decide on now is what type of control it will be in DCS-BIOS. There are a lot of them. This one was simple though. ```defineToggleSwitch``` makes the most sense.

![p51_gen_lua_definition](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/3af4594f-5022-4072-bbf6-bfc6cad3d4a5)

* ```GEN```, this is the unique name for the DCS-BIOS control, name your controls so it is easy to understand what it is.
* ```Right Switch Panel``` is the category, the rest of the switches on the same panel would use this category too.
* ```Generator```, description. Here you can add a little more context if necessary.


[Back](https://github.com/DCS-Skunkworks/dcs-bios/wiki/Create-a-DCS%E2%80%90BIOS-Control)