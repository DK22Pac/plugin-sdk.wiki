To create a new plugin, create a new Plugin-SDK project in your IDE.

- [Creating a Plugin-SDK Project](#creating-a-plugin-sdk-project)
- [Building a Plugin-SDK Project](#building)

## Creating a Plugin-SDK Project

This page assumes that you have fully set up your development environment, environment variables, and built the needed plugins, if not, please check out:
- [Setting up your development environment](https://github.com/DK22Pac/plugin-sdk/wiki/Installing-development-environment-(IDE))
- [Environment variables and building the plugins](https://github.com/DK22Pac/plugin-sdk/wiki/Set-up-plugin-sdk)

### Visual Studio

Currently there are two ways to create your plugin, the old way might still work for older versions of Visual Studio, but does not work for the 2022 version and probably future versions.   
The new way should support all versions of Visual Studio.

- [New way](#new-way)
- [Old way](#old-way)
  
#### New way

In your plugin-sdk root folder, launch the script `./tools/myplugin-gen/Generate MyPlugin.bat`
A command prompt will be spawned, asking you for the game you want to create a plugin for, as of the time of writing, here are the supported inputs:
- `GTA2`
- `GTA3`
- `GTAVC`
- `GTASA`
- `GTA4`

You can also type `HELP` for the list of allowed inputs.   
Once a game has been chosen, you will be asked for a project name, the name cannot be empty.   
Finally, you will need to enter your Visual Studio version for the project.

[![Img1New](https://i.imgur.com/5XlyoZ1.png)](https://i.imgur.com/5XlyoZ1.png)

Your project will be generated in the directory `./tools/myplugin-gen/generated/` as a directory with the project name you entered as identifier, this directory will contain the `sln` file inside the `project_files` directory.

You can now open this file with Visual Studio to start working on your plugin.

#### Old way

Select `File`>`New`>`Project...` in the menu.

In the project creation window, select category `Visual C++`>`Plugin-SDK`, and select `Plugin-SDK Project` template.

[![Img1](https://i.imgur.com/e8xfgiEl.png)](https://i.imgur.com/e8xfgiE.png)

Then, in the Plugin-SDK Project Wizard window, configure the project and complete the creation.

>! You can use [Special variables for Project Wizard](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A1%D0%BF%D0%B5%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%BB%D1%8F-%D0%9C%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B0-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

[![Img2](https://i.imgur.com/rJSeveMl.png)](https://i.imgur.com/rJSeveM.png)

### Code::Blocks

Select `File`>`New`>`Project...` in the menu. In the project creation window, select `Plugin-SDK` category and `Plugin-SDK Project` template.

[![Img4](https://i.imgur.com/pOBwuWEl.png)](https://i.imgur.com/pOBwuWE.png)

>! Try not to use space characters in project paths in Code::Blocks

Then, in the Plugin-SDK Project Wizard window, configure the project and complete the creation.

>! You can use [Special variables for Project Wizard](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A1%D0%BF%D0%B5%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%BB%D1%8F-%D0%9C%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B0-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

[![Img5](https://i.imgur.com/FOWbrV8l.png)](https://i.imgur.com/FOWbrV8.png)

## Building

The project is ready for building right after the creation.

When building a final version of your plugin, use `Release` mode.

## See also

[Installing development environment (IDE)](https://github.com/DK22Pac/plugin-sdk/wiki/Installing-development-environment-(IDE))

[Set up plugin-sdk](https://github.com/DK22Pac/plugin-sdk/wiki/Set-up-plugin-sdk)