## Recommended editor is :
* VS Code
* sumneko Lua Extension

## DCS API
Add DCS API definitions file ```DCS_API.lua``` to VS Code ```workspace.library```, with that VS Code can identify the DCS APIs being called from the code.

## DCS Scripts folder
Make a symbolic link in your DCS Scripts folder pointing to your git repo. This makes it easy to develop and then handle git operations from the repo location.

Assuming your DCS-BIOS repo is under ```C:\coding\GitHub\dcs-bios\``` the command would be:

```mklink /d "C:\Users\<your username>\Saved Games\DCS\Scripts\DCS-BIOS" "C:\coding\GitHub\dcs-bios\Scripts\DCS-BIOS"```


## Screenshots from VS Code

![p51_vscode_syntax_highlight](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/3a7dc634-8125-442e-adda-d1617eac52f0)


![p51_vscode_dcs_api](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/8810ce6f-ef47-4b74-8131-b7447d3733fc)


