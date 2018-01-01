Writing plugins with plugin-sdk implies the use of Microsoft Visual Studio or Code::Blocks. A detailed list of supported development environments can be found below.

| IDE                | Creating a new project | Multi-target project | Compiler |
| ------------------ | ---------------------- | -------------------- | -------- |
| Visual Studio 2017 | Project Wizard         | Yes                  | msbuild  |
| Visual Studio 2015 | Project Wizard         | Yes                  | msbuild  |
| Visual Studio 2013 | Project templates      | No                   | mingw-64 |
| Visual Studio 2012 | Project templates      | No                   | mingw-64 |
| Visual Studio 2010 | Project templates      | No                   | mingw-64 |
| Code::Blocks       | Project Wizard         | Yes                  | mingw-64 |

> ! For Code::Blocks, and also for Visual Studio versions before 2015 you will also need to install the compiler (mingw) (for details, see [Installing mingw-64](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-mingw-64)).

## Visual Studio

When installing Visual Studio, make sure that you have selected these components:
* **Common tools for VC++**
* **Windows SDK** (not needed for Visual Studio 2010-2013)
* **Windows XP Support for C++** (not needed for Visual Studio 2010-2013)

> ! The names of these components may differ slightly in different versions of Visual Studio.

### Visual Studio 2017

Visual Studio 2017 is distributed in three main versions - Community, Professional and Enterprise.

You can download Visual Studio 2017 at the page https://www.visualstudio.com/downloads/

The Community version is available for free, Professional and Enterprise versions are available for trial period.

In the installer window, select the "Develop classic applications in C++" component, and on the right, in the "Summary" section, select these components:

![Img1](http://i.imgur.com/0J7EIbp.png)

For more detailed settings, go to the "Individual components" tab. Here you can enable the Git and GitHub extensions for Visual Studio.

![Img2](http://i.imgur.com/I6s1Y1C.png)

In the "Language Packages" tab, select the languages ​​you want.

![Img3](http://i.imgur.com/c75PCTJ.png)

When you start Visual Studio for the first time, you need to select a color theme, as well as the parameters of the development environment ("Visual C++").

## Code::Blocks

Download the latest Code::Blocks version and get installation instructions at the [official Code::Blocks website](http://www.codeblocks.org/downloads/26) (Download the regular version there, usually called as `codeblocks-***-setup.exe`, where `***` is a Code::Blocks version.

Once you launhed Code::Blocks installer, click `Next` on `Welcome` screen, and accept `License Agreement`. Select `Full` installation type on `Choose components` screen:

![Img4](https://i.imgur.com/xIwcT7t.png)

Then, select destination folder and click `Install`. Run Code::Blocks after installation. Skip `Compilers auto-detection` window if it was shown. Go to `Settings` > `Compiler...` and open `Toolchain executables` tab.

Select `Compiler's installation directory` (a directory where MinGW compiler was installed) and then setup all other parameters as shown on a screen below:

![Img5](https://i.imgur.com/xsnLVRo.png)

Save your changes by pressing `OK` button.

### Additional setup

A `SpellChecker` plugin for Code::Blocks is enabled by default, and it may be annoying for you sometimes.
Go to `Settings` > `Editor` and select `SpellCheker` tab on the left panel and disable `Enable online spell checker` option.

### Paths restriction

Try to avoid paths with space characters in Code::Blocks. This applies to project folder path, along with paths to plugin-sdk folder, paths to CLEO SDK and DirectX SDK folders and paths to GTA folders.

## See also

[Set up plugin-sdk](https://github.com/DK22Pac/plugin-sdk/wiki/Set-up-plugin-sdk)