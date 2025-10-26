Following process will require **Visual Studio 2022** or later with **latest C++** language support installed on your machine. If you do not have it yet see [Installing development environment (IDE)](https://github.com/DK22Pac/plugin-sdk/wiki/Installing-development-environment-(IDE)).

# Copy Plugin-SDK repository to your disk

> ! Plugin-SDK will need about 1 GB of disk space per each supported game. Make sure to locate it on disk drive with sufficient free space available.

## Clone the repository...
Clone the `https://github.com/DK22Pac/plugin-sdk.git` repository to your machine.  
If you do not know what it means, I warmly recommend you to learn about [Version Control](https://en.wikipedia.org/wiki/Version_control). It is standard practice in the software development world to use code management tools to keep track of changes in projects.  
Plugin-SDK uses the most popular version control software: **Git**. Many people interact with it through a command console, but you might like to start with a user-friendly graphical interface, like for example [Git Extensions](https://gitextensions.github.io/) or [TortoiseGit](https://tortoisegit.org/).
> ! Git can be installed during Visual Studio installation by selecting the corresponding item in the installer.

## ... or download the files
If you are not feeling confident enough yet to use the Git you can then just download and extract the contents of the [archive](https://github.com/DK22Pac/plugin-sdk/archive/refs/heads/master.zip).

# Configure and build the Plugin-SDK
## 1. Setup environment variables
Plugin-SDK itself and later your own plugin projects will locate the PSDK and other needed components using **environment variables** configured in the operating system. This eliminates the need for specifying exact paths in your projects, meaning they can be placed or moved anywhere on your computer. It also guarantees that the project can be used on other people's machines (if you decide to make your plugin open sourced).

Launch `installer-launcher.exe` application located in the `plugin-sdk` folder:  
<p align="center"><img width="162" height="144" alt="image" src="https://github.com/user-attachments/assets/d610ec29-6e23-42cd-9545-30662dafbe57" /></p>  

> ! If you have problems running the application, make sure you have [.NET Framework 4.8 runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net48-web-installer) installed.  

<p align="center"><img width="800" height="347" alt="Installer wizard application's paths setup form" src="https://github.com/user-attachments/assets/5f63679a-e522-44e6-86e6-12a2f566d997" /></p>  

On first startup, the application will try to automatically detect directory paths to Plugin-SDK and installed GTA games.
You can then manually point out the missed locations using the `...` button next to the path's text boxes. Not all paths are neccesary and can be specified later if needed.

> ! Auto-detection can be triggered again by clearing the contents of the Plugin-SDK path edition text box, applying the changes with **Enter** key, then restarting the installer application.  
  
The Plugin-SDK and at least one game directory needs to be specified in order to proceed to the next step.
More information about variables can be found [here](https://github.com/DK22Pac/plugin-sdk/wiki/Environment-Variables-for-plugin-sdk).

## 2. Generate Plugin-SDK solution/workspace
<p align="center"><img width="800" height="101" alt="image" src="https://github.com/user-attachments/assets/e588d341-1d43-44d7-a145-90f1c7646a70" /></p>  

In this step there is not much to do, but click the button. The console window will pop up and after several seconds, the **plugin.sln** project file should be generated in Plugin-SDK directory, enabling you to proceed with the third step.

## 3. Building plugin binaries
<p align="center">
<img width="800" height="154" alt="image" src="https://github.com/user-attachments/assets/bc652a71-ac8f-4565-b79e-173918149761" />
</p>  

In order to later use in your projects, first Plugin-SDK libraries have to be built. Check target games you wish to develop plugins for on the list.
The public release of your plugins will be built using **release configuration**, but for development process it will be handy using **debug configuration**. It opens the way to debug code execution using Visual Studio's built-in debugger.  
After selecting configurations, click the `Visual Studio` button below to start the building process. For each configuration, a console window will appear. Compilation of a single target can take up to a few minutes.  

Having at least one plugin binary built finishes the Plugin-SDK setup process. More targets can be built later.

# What's next?
[Creating a new plugin with the Plugin-SDK](https://github.com/DK22Pac/plugin-sdk/wiki/Creating-a-new-plugin-in-plugin-sdk)