To create a new plugin, create a new Plugin-SDK project in your IDE.

## Creating a Plugin-SDK Project

### Visual Studio

Select `File`>`New`>`Project...` in the menu.

#### Visual Studio 2015-...

In the project creation window, select category `Visual C++`>`Plugin-SDK`, and select `Plugin-SDK Project` template.

[![Img1](https://i.imgur.com/e8xfgiEl.png)](https://i.imgur.com/e8xfgiE.png)

Then, in the Plugin-SDK Project Wizard window, configure the project and complete the creation.

>! You can use [Special variables for Project Wizard](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A1%D0%BF%D0%B5%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%BB%D1%8F-%D0%9C%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B0-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

[![Img2](https://i.imgur.com/rJSeveMl.png)](https://i.imgur.com/rJSeveM.png)

#### Visual Studio 2010-2013

In the project creation window, select category `Other languages`>`Visual C#`*>`Plugin-SDK`, select required Plugin-SDK template (ASI/CLEO plugin, with D3D/Limit Adjuster support) and complete the creation.

>\* There are no C++ templates category in Visual Studio 2010-2013, that's why Plugin-SDK templates are placed in C# category

[![Img3](https://i.imgur.com/NKd2y4cl.png)](https://i.imgur.com/NKd2y4c.png)

### Code::Blocks

Select `File`>`New`>`Project...` in the menu. In the project creation window, select `Plugin-SDK` category and `Plugin-SDK Project` template.

[![Img4](https://i.imgur.com/pOBwuWEl.png)](https://i.imgur.com/pOBwuWE.png)

>! Try not to use space characters in project paths in Code::Blocks

Then, in the Plugin-SDK Project Wizard window, configure the project and complete the creation.

>! You can use [Special variables for Project Wizard](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A1%D0%BF%D0%B5%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%BB%D1%8F-%D0%9C%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B0-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

[![Img5](https://i.imgur.com/FOWbrV8l.png)](https://i.imgur.com/FOWbrV8.png)

### Additional configuration for created project

If you create a project for several games in `Visual Studio 2015 -...`, then in the created project you will have such configuration names:

```
GTA3 Release | x86
...
GTAVC zDebug | x86
```

To put the game name to the platform field, you can use the `Configuration Manager` to rename solution configurations.

```
Release | GTA3
...
zDebug | GTAVC
```

>! Do this only if you know how to use the `Configuration Manager` and wish to improve the work with your project.

>! Unfortunately, current versions of `Visual Studio SDK` don't allow to perform this renaming automatically.

>! If you don't want to do this procedure each time you create a project, you can also simply increase the size of the field with project configuration name (see [topic at msdn forums](https://social.msdn.microsoft.com/Forums/vstudio/en-US/7b6a504c-7df0-40b3-900f-4ff49a7b0f95/how-to-change-the-width-of-solution-configurations-dropdown-list-in-the-ide-toolbar?forum=vsx))

## Building

The project is ready for building right after the creation.

When building a final version of your plugin, use `Relase` mode.

## See also

[Installing development environment (IDE)](https://github.com/DK22Pac/plugin-sdk/wiki/Installing-development-environment-(IDE))

[Set up plugin-sdk](https://github.com/DK22Pac/plugin-sdk/wiki/Set-up-plugin-sdk)