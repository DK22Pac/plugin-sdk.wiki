Writing plugins with plugin-sdk requires Microsoft Visual Studio 2010 or higher.
It's recommended to use the latest Visual Studio version, 2017.
> ! Earlier versions of Visual Studio (before 2015) do not support the latest C++ standard, so you should also install a compiler (mingw-64) to be able to compile in these versions.

This article is written to clarify some aspects of installing Visual Studio, which may seem like a complex process for people who have not worked with it before.

Visual Studio 2017 is distributed in three main versions - Community, Professional and Enterprise.

You can download Visual Studio 2017 at the page https://www.visualstudio.com/downloads/

The Community version is available for free, Professional and Enterprise versions are available for trial period.

In the installer window, select the "Develop classic applications in C++" component, and on the right, in the "Summary" section, select these components:

![Img1](http://i.imgur.com/0J7EIbp.png)

For more detailed settings, go to the "Individual components" tab. Here you can enable the Git and GitHub extensions for Visual Studio.

![Img2](http://i.imgur.com/I6s1Y1C.png)

In the "Language Packages" tab, select the languages ​​you want.

![Img3](http://i.imgur.com/c75PCTJ.png)

When you start Visual Studio for the first time, you need to select a color theme, as well as the parameters of the development environment ("Visual C ++").


After installing Visual Studio, you can proceed to install the plugin-sdk components (see [Configuring plugin-sdk (detailed instructions)](https://github.com/DK22Pac/plugin-sdk/wiki/Configuring-plugin-sdk-(detailed-instructions))).