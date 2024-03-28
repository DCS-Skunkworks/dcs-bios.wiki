## Recommended editor is VS Code

### Opening DCS-BIOS in VS Code
Always open ```the root folder``` in the DCS-BIOS repository. This way all the settings files for VS Code are loaded.

## DCS API
Add DCS API definitions file ```DCS_API_defs.lua``` to VS Code ```workspace.library```, with that VS Code can identify the DCS APIs being called from the code.

## DCS Scripts folder
Make a symbolic link in your DCS Scripts folder pointing to your git repo. This makes it easy to develop and then handle git operations from the repo location.

Assuming your DCS-BIOS repo is under ```C:\coding\GitHub\dcs-bios\``` the command would be:

```mklink /d "C:\Users\<your username>\Saved Games\DCS\Scripts\DCS-BIOS" "C:\coding\GitHub\dcs-bios\Scripts\DCS-BIOS"```

## Extensions
When you open the DCS-BIOS ```root repo folder``` ```VS Code``` will suggest recommended extensions. Install these.

<img width="465" alt="vs_code_extension_recommendations" src="https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/080956e1-a74e-4706-a8cd-7ccbe4570441">

## [Install lua interpreter](https://github.com/DCS-Skunkworks/dcs-bios/wiki/Install-local-lua-interpreter)
This is recommended.

## Screenshots from VS Code

![p51_vscode_syntax_highlight](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/3a7dc634-8125-442e-adda-d1617eac52f0)


![p51_vscode_dcs_api](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/8810ce6f-ef47-4b74-8131-b7447d3733fc)


![compile_dcs-bios](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/44852b19-1845-48ea-97d8-381e90d54a8d)
