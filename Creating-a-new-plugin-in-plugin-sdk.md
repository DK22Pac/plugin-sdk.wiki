The new user plugin creation process requires correctly installed and configured Plugin-SDK. Before starting, make sure instructions from [Plugin-SDK installation guide](https://github.com/DK22Pac/plugin-sdk/wiki/Set-up-plugin-sdk) were performed.

# Creating an new plugin project
Launch `installer-launcher.exe` application located in the Plugin-SDK directory:
<p align="center"><img width="162" height="144" alt="image" src="https://github.com/user-attachments/assets/0c0fdd5e-807a-446a-99ef-d75b4859b4a2" /></p>  

If SDK was correctly configured you will be able to access the new plugin creation form:
<p align="center"><img width="800" height="367" alt="image" src="https://github.com/user-attachments/assets/f42f68a5-8d3d-4457-8509-e9fcb5f1e833" /></p>  

From here the process is straightforward: enter your plugin name, select the games it will support and press the `Visual Studio` button below. The console window will show up for a moment. If the generation success, the directory containing the generated plugin project will automatically open up. You can relocate your project files from this default location into more suitable place.  

>! Do not get greedy when selecting supported games. Choosing them here just means a new platform configuration will be added to the project. Plugin code will not magically fit itself for the multiple games. While classic or Definitive Edition trilogies (GTA3, GTA Vice City and GTA San Andreas) are similar to each other and will share most of the plugin code, adding additional support for, for example, GTA IV will require more work.

>! Take note that you can select support for the games for which Plugin-SDK binaries have not been built yet. The newly generated plugin project will still be valid, but before trying to compile it, you will need to go back to the installer's 3rd step form and build the missing binaries.

# Developing the plugin
## Opening the project
After generating and placing project files in your desired directory, you can proceed and open the solution by clicking on the file with the **.sln** file type extension. Visual Studio will start up, and your project should be opened. Go to the panel on the left and expand the project files tree. Double-click on the **Main.cpp** file.  
<p align="center"><img width="779" height="218" alt="image" src="https://github.com/user-attachments/assets/29cf6563-adb7-4890-be6b-47a29a6260b8" /></p>  

The file editor will open the plugin source file that the installation wizard created for you.
There is already some initial example code to start with: counting render frames and displaying that information as an on-screen text message.

## Building
The project is ready for building right after the creation. Go to the **Build** at the top of the window and select **Build solution** (or use the **Ctr+B** keyboard shortcut).

Compilation will start and if everything goes smoothly in the output window at the bottom you should see messages like:  
```
Build started...
1>------ Build started: Project: MyPlugin, Configuration: Debug GTA3 Win32 ------
1>MyPlugin.vcxproj -> D:\MyProjects\GTA\MyPlugin\bin\GTA3\Debug\MyPlugin.III.asi
1>INFO: No running task with such criteria found.
1>D:\MyProjects\GTA\MyPlugin\bin\GTA3\Debug\MyPlugin.III.asi
1>Count of copied files: 1.
========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
========== Elapsed 00:04,742 ==========
```
Three things happened there:
* plugin file was created (usually .ASI filetype extension)
* the target GTA game process was stopped if running (necessary when installing/updating ASI plugins)
* generated plugin file was copied into the target game (usually into the `scripts` subdirectory)  

>! If you see an error message like `fatal error LNK1104: cannot open file 'plugin_iii’d.lib'` it means that the plugin binary for that game configuration has not been built yet. Go back to the installer wizard and use the Step 3 form to do so.  

>! If you see an error message like `fatal error C1083: cannot open include file: 'expected': No such file or directory` it means your Visual Studio does not support latest C++ language. Fix it using **Visual Studio Installer** (already present on your machine, look for it in the start menu) by upgrading to the **Visual Studio 2022** or installing the missing C++ components.

When building a final version of your plugin for public release, make sure to use the `Release` configuration.

## Running the plugin
After building and automatically copying the plugin file into the game directory, you are ready to run it for the first time.  
Go to the **Debug** menu at the top of the window and select **Start Debugging** (or use **F5** keyboard shortcut). The game will start up, then if you start new or load saved game, the text on the screen should appear:
<p align="center"><img width="797" height="305" alt="image" src="https://github.com/user-attachments/assets/914b9ca1-1ae3-46d2-bf34-c3df9b586c3c" /></p>  

Congratulations! You just created your first working plugin!  
  
>! If you do not see the new text it might mean your game it not setup to run ASI plugins at all. Make sure you have some **ASI Loader** installed. If your project type is CLEO plugin it will require the CLEO to be installed and running too.
