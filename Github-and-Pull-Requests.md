# How to submit PR to the main DCS-BIOS repo

Table of contents 

* [Workflow](#Workflow)
* [Files of interest](#Files-of-interest)
* [Fork DCS-BIOS to your own Github page](#Fork-DCS-BIOS-to-your-own-Github-page)
* [Install Github Desktop and clone your fork](#Install-Github-Desktop-and-clone-your-fork)
* [Editing code and creating a pull request](#Editing-code-and-creating-a-pull-request)
* [Sync your fork](#Sync-your-fork)
* [Delete your branches](#Delete-your-branches)
* [Setup local lua interpreter](#Setup-local-lua-interpreter)

## Workflow

![workflow](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/e37773a0-5660-483c-9896-00e0f72ee34c)



## Files of interest

* \<aircraft\>.json
* \<aircraft\>.jsonp
* Addresses.h

Changing an ```<aircraft>.lua``` file might produce changes in other files. This depends on what has changed.
A new control will change all of above files. If these files changes then include them in the pull request.

You generate the new files by either:
* starting a DCS mission
* compile the ```DCS-BIOS``` code via ```VS Code``` (requires local lua interpreter)

## Fork DCS-BIOS to your own Github page

Click ```Fork``` and a dialog window will open.

![fork1](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/08244927-65fe-44aa-a762-bff4139cad71)

---

Here just make sure that you are the ```owner``` of the fork.

![fork2](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/787ec0d0-0701-48bb-83f5-843050b407d7)

---

This is how it should look now on *your* Github page.

![fork3](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/3fbe2623-0f3d-48b5-8071-6c60888313af)

## Install Github Desktop and clone your fork

![github_desktop](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/ba494f1a-f8a0-4d26-9f38-8dcf27c6a854)

Login to your Github account in Github Desktop.

Create a ```directory``` in which your repositories will be.

---

In Github Desktop click ```Clone repository```.

![clone0](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/df1d04ae-6b14-4816-acc0-04a8bbb9dce1)


---

Select your ```DCS-BIOS``` fork from the list. Make sure ```Local path``` is correct. This is the main folder under which all Github Desktop cloned repos will be.

![clone1](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/f72ef054-1d34-4bf6-a7a1-25de7d4218cc)

---

Select ```Contribute to parent project``` as you will submit PR to the original repository.

![clone2](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/556f47e7-db1b-46a6-8ab4-6ddf480d9d5d)

## Editing code and creating a pull request

[Use VS Code for editing](https://github.com/DCS-Skunkworks/dcs-bios/wiki/VS-Code-setup). *Read the information on how to properly setup VS Code to use the correct extensions*.

Do the changes you want made. When file is saved it will show in Github Desktop. *If* any other changes are visible then inspect these in case you have modified them by accident.

![pr1_crop](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/d435376d-c740-4bb8-b133-5239948a0167)

---

Enter a commit message describing the changes. Keep it brief and use the ```Description``` field for longer text. 

*Do not* click ```Commit``` yet.

![pr2_crop](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/16ea047a-5cda-42e2-bf4a-a78282acca38)

---

Now create a new branch for your changes.

![pr3](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/0d71b62d-7266-46fd-8854-d7e87b9750a4)

---

You can use the same text as you did for the commit message.

Click ```Create branch```.

![pr4](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/c00ec17f-44b3-4034-8648-f0b2dd67fad8)

---

Bring your changes to the new branch.

![pr5](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/cff75639-b6bf-479d-87e8-f34d5555c68e)

---

You can now see the current branch and that it points to the new branch. Now you are ready to click the ```Commit``` button.

![pr6_crop](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/3a5b811c-b114-4135-88c7-9fa813eb730b)

---

This is how it looks after clicking ```Commit```. Now click ```Publish branch```.

![pr7_crop](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/b2a9c8ff-8783-4efa-ac62-31488d72c89e)

---

Now you want to create a pull request. You can to that from the menu or from your Github fork.

![create_pr](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/92535ea7-d62d-4982-b5cc-c55e189e7b63)

---

This is the last step for you. When you have created the PR someone from the DCS-BIOS team will look at it and:
* approve it
* request changes
* deny it

If you are requested to make changes, just commit and push the changes in Github Desktop and it will show in the PR.

![pr9](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/b042dbde-1c1e-45cf-8361-8ab7dca4e19a)

## Sync your fork
Once your PR has been merged you need to sync ```your fork``` and you can delete the branch from your ```local repository``` and from your ```Github account repository```.

![synch_fork](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/238e991a-b9a4-4550-944c-d497efb6fcb6)

## Delete your branches
When you know your work is merged there is no need to keep the branch any longer and you can delete it via ```Github Desktop```.

![delete_branch](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/69819ce6-d9c8-4531-8dd4-1a51e353af27)

The ```Yes delete this branch on the remote``` means the branch on your Github account fork.
![delete_branch2](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/1f1c9bcc-50db-4397-a1a5-a6e02d708df1)

## Setup local lua interpreter
With a ```local lua interpreter``` you can in ```VS Code``` validate the code and generate the new ```JSON``` files and ```Addresses.h``` file.
Visit [this](https://github.com/DCS-Skunkworks/dcs-bios/wiki/Install-local-lua-interpreter) page for information on how to install it.

![actions](https://github.com/DCS-Skunkworks/dcs-bios/assets/10453261/361064cf-63f5-47d6-81b6-4306268f4b2f)


