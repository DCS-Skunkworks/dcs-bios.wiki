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
Now we have ```102``` which is the ```argument_id``` for the control.

Now we need the device category ID which we will find from several files.

![p51_gen_clickable_data_device](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/a409d5a5-a164-48ab-ab50-6d66acc3276c)
