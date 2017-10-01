## 1. Installing programs to work with the repository
You can use special programs to update/modify the repository:

[Git](https://git-scm.com)

[TortoiseGit](https://tortoisegit.org)

Download `Git`, install, download `TortoiseGit`, install. After that, new items will appear in the Windows context menu.

## 2. Copying plugin-sdk repository to your disk

Open `plugin-sdk` page on` github`, press the `Clone or Download` button, and copy the link:

![Img1](http://i.imgur.com/CdMvdeP.png)

Now go to the folder with your projects (if there is already a plugin-sdk folder - delete it), click `RMB`, then `Git Clone`:

![Img2](http://i.imgur.com/LTKDVAc.png)

If the link was copied correctly, the program will set everything up:

![Img3](http://i.imgur.com/T2dizUI.png)

Click `OK`, after downloading -` Close`.

Now you will have the repository folder of plugin-sdk.

![Img4](http://i.imgur.com/pNlgHaz.png)

## 3. Setting required Environment Variables

To successfully build plugin-sdk you must set global variables pointing to required compilation components.

[Description of common variables](https://github.com/DK22Pac/plugin-sdk/wiki/Environment-Variables-for-plugin-sdk)

## 4. Installing mingw-64 (Only for Visual Studio 2010-2013, Code::Blocks and CodeLite)

If you use Visual Studio 2010-2013, Code::Blocks or CodeLite, you must install mingw-64.
See detailed guide [Installing mingw-64](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-mingw-64)

## 5. Building plugin-sdk

Go to the `plugin-sdk\tools\generate`, and run .bat file for your IDE. When it says "Done", close the window and open newly-generated solution (Visual Studio) or workspace (Code::Blocks, CodeLite) file in your IDE. Now build solution/workspace in Release in Debug modes.

### Visual Studio

Choose `Release` building mode:

![Img5](http://i.imgur.com/EHUiQoQ.png)

Now build projects: press `F7`. This operation will take some time.

Now switch to `Debug` building mode, and build projects again - press `F7`.

## 6. Installing project templates

### Visual Studio

1) Open `plugin-sdk-project-wizard.exe` in `plugin-sdk\tools\plugin-sdk-project-wizard` folder

2) Setup parameters

![Img1](http://i.imgur.com/uy0mdRv.png)

Note, not all parameters are required. There are some optional parameters.
For example, if you do not plan to create CLEO plugins, you do not need to specify paths to the CLEO SDK folder and the output folder for CLEO plugins.
Or, if you plan to create plugins for GTA San Andreas only, you can safely leave "Vice City" and "GTA III" tabs blank.

3) Press `Generate` button

New templates will be created in "ASI" (.asi plugins) and "CLEO" (.cleo plugins) folders in "Plugin-SDK" folder.

Now you can create ASI/CLEO plugins in Visual Studio.

![Img2](http://i.imgur.com/eaPCFV4.png)

-------------------------------

More details about updating plugin-sdk repository and making your changes: [Updating plugin sdk and making your changes](https://github.com/DK22Pac/plugin-sdk/wiki/Updating-plugin-sdk-and-making-your-changes)