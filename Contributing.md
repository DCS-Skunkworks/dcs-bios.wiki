## Fork
Fork the repository to your account and from there make pull requests of your modified code.
[This information ](https://stackoverflow.com/questions/9257533/what-is-the-difference-between-origin-and-upstream-on-github/9257901#9257901) explains how the setup works.

## Github Desktop
This is an easy to use visual tool. When cloning your fork to your PC make sure to select ```To contribute to the parent project``` when asked.

## DCS
* All aircraft files are located in folder ```DCS World\Mods\aircraft\```.
* ```DCS World\bin\ModelViewer2.exe```, this is the tool used for finding out the control ID (*argument*) for a cockpit control
* ```DCS World\Mods\aircraft\<airplane>\Cockpit\Scripts\```, here you will find lua files containing necessary cockpit control information

Common files are :
* devices.lua
* clickabledata.lua
* mainpanel_init.lua

There are other files that you will need to get information from, it varies between airplanes. 