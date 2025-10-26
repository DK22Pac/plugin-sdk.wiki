The new user plugin creation process requires correctly installed and configured Plugin-SDK. Before starting, make sure instructions from [Plugin-SDK installation guide](https://github.com/DK22Pac/plugin-sdk/wiki/Set-up-plugin-sdk) were performed.

# Creating an new plugin project
Start `installer-launcher.exe` application located in the Plugin-SDK directory:
<p align="center"><img width="162" height="144" alt="image" src="https://github.com/user-attachments/assets/0c0fdd5e-807a-446a-99ef-d75b4859b4a2" /></p>  

If SDK was correctly configured you will be able to access the new plugin creation form:
<p align="center"><img width="800" height="367" alt="image" src="https://github.com/user-attachments/assets/f42f68a5-8d3d-4457-8509-e9fcb5f1e833" /></p>  

From here the process is straightforward: enter your plugin name, select the games it will support and press the `Visual Studio` button below. The console window will show up for a moment. If the generation success, the directory containing the generated plugin project will automatically open up. You can relocate your project files from this default location into more suitable place.  

>! Do not get greedy when selecting supported games. Choosing them here just means a new platform configuration will be added to the project. Plugin code will not magically fit itself for the multiple games. While titles of classic or Definitive Edition trilogies (GTA3, GTA Vice City and GTA San Andreas) are similar to each other and will share most of the plugin code, adding additional support for, for example, GTA IV will require more work.

>! Take note that you can select support for the games for which Plugin-SDK binaries have not been built yet. The newly generated plugin project will still be valid, but before trying to compile it, you will need to go back to the installer's 3rd step form and build the missing binaries.

# Developing the plugin
## Opening the project
After generating and placing project files in your desired directory, you can proceed and open the solution by clicking on the file with the `.sln` file type extension. Visual Studio will start up, and your project should be opened. Go to the panel on the left and expand the project files tree. Double-click on the **Main.cpp** file.  
<p align="center"><img width="779" height="218" alt="image" src="https://github.com/user-attachments/assets/29cf6563-adb7-4890-be6b-47a29a6260b8" /></p>  

The file editor will open the plugin source file that the installation wizard created for you.
There is already some initial example code to start with: counting render frames and displaying that information as an on-screen text message.

## Building
The project is ready for building right after the creation. Go to the **Build** menu at the top of the window and select **Build solution** (or use the **Ctr+B** keyboard shortcut).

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
Go to the **Debug** menu at the top of the window and select **Start Debugging** (or use **F5** keyboard shortcut). The game will launch up, then if you start new or load saved game, the text on the screen should appear:
<p align="center"><img width="797" height="305" alt="image" src="https://github.com/user-attachments/assets/914b9ca1-1ae3-46d2-bf34-c3df9b586c3c" /></p>  

Congratulations! You just created your first working plugin!  
  
>! If you do not see the new text it might mean your game it not setup to run ASI plugins at all. Make sure you have some **ASI Loader** installed. If your project type is CLEO plugin it will require the CLEO to be installed and running too.

## Debugging
Developing software does not always go according to the imagination. Fortunately, we have tools to help the situation. One of them is named **Debugger**.
It is a built-in Visual Studio feature allowing to monitor execution and inspect the state of the developed application.  
To start debugging, your code needs to be compiled in debug mode. Make sure debug configuration is selected and then build the project:
<p align="center"><img width="408" height="84" alt="image" src="https://github.com/user-attachments/assets/45de4bef-e02b-45c8-b5ae-9cfad4438c38" /></p>  

Plugin compiled and ran in debug mode will automatically pause on critical errors (catching the exceptions) and Visual Studio will show the exact line in your code where it occurred. You also will be able to manually place **breakpoints** pause program execution at desired code locations.

>! Debugger pausing your plugin will also cause the game process to be paused. This means it is not going to listen to and process any events, including requests for window minimization (so-called ALT-TABing). If the game is running in full screen mode, it will result in trapping you in the paused game with no way to switch to other window.  
It is recommended during debugging to run the game in windowed mode. Use [Windowed Mode plugin](https://github.com/ThirteenAG/III.VC.SA.WindowedMode/releases) to do so.  

### Using Breakpoints
Breakpoints are kind of traps you can place around the source code. Whenever execution happens there process will be caught and paused. The current state of the application with the attached debugger can be inspected to check, for example, the current values of variables.
To create or remove breakpoints in Visual Studio, put your cursor in the code line and press the **F9** shortcut key. The same effect can also be achieved by clicking on the ribbon on the left-hand side of the code editor window:
<p align="center"><img width="668" height="125" alt="Source code line with breakpoint" src="https://github.com/user-attachments/assets/eabe7b59-cce4-4537-9e9d-af6e489c7bad" /></p>  

Breakpoint presence is indicated by a round red icon on the left of the code line. When the game tries to execute this line of code, it will be paused and the Visual Studio window will pop up. There you will also see the yellow arrow indicating the current program execution position. Hovering the mouse cursor over, for example, `m_frame` variable will show its current value:
<p align="center"><img width="668" height="133" alt="image" src="https://github.com/user-attachments/assets/1f79ce30-1b14-4f3f-a627-2563cd172e46" /></p>  

If you press the **F10** key (or use menu **Debug > Step Over**) you will allow the application to execute a single code instruction. The program will be paused again and the hovering over `m_frame` variable will reveal that, in fact, its value has been incremented by one:
<p align="center"><img width="668" height="133" alt="image" src="https://github.com/user-attachments/assets/7d8716c7-0895-47e5-8917-cb8c0bde33d1" /></p>  
It can be seen that the yellow arrow has moved to the line code containing the next executable instruction.

Now press **F5** to allow the application to run free. It will stop again at the breakpoint that is still there. Remove it in the same way as it was created, then press **F5** again. The game's behavior will now go back to normal.

Using a debugger is not Plugin-SDK specific, you can learn more about it from general software development training materials. See for example [Microsoft's tutorial](https://learn.microsoft.com/en-us/visualstudio/debugger/getting-started-with-the-debugger-cpp).

>! What if debugging does not work? Make sure to check the following aspects:
>* Are you launching the game from Visual Studio using the Start Debugging action (the **F5** key)?
>* Is the plugin loaded by the game at all?
>* Are you using the debug configuration and the plugin was built using it?
>* Is the version of the plugin currently installed in the game folder reflecting your current code? Use the Rebuild option if necessary.
>* There are no duplicates of your plugin in the game. Maybe the effects you are seeing are the result of some other plugin?