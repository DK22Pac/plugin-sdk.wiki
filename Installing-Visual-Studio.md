Writing plugins with plugin-sdk requires Microsoft Visual Studio 2017.
> ! Earlier versions of Visual Studio (before 2015) do not support the latest C++ standard, so the use of plugin-sdk in these versions is not possible.

This article is written to clarify some aspects of installing Visual Studio, which may seem like a complex process for people who have not worked with it before.

Visual Studio 2017 is distributed in three main versions - Community, Professional and Enterprise.

You can download Visual Studio 2017 at the page https://www.visualstudio.com/ru/downloads/

The Community version is available for free, Professional and Enterprise versions are available for trial period.

In the installer window, select the "Develop classic applications in C++" component, and on the right, in the "Summary" section, select these components:

![Img1](http://i.imgur.com/0J7EIbp.png)

For more detailed settings, go to the "Individual components" tab. Here you can enable the Git and GitHub extensions for Visual Studio.

![Img2](http://i.imgur.com/I6s1Y1C.png)

Во вкладке "Языковые пакеты" выбираем нужные языки.

![Img3](http://i.imgur.com/c75PCTJ.png)

In the "Language Packages" tab, select the languages ​​you want.

When you start Visual Studio for the first time, you need to select a color theme, as well as the parameters of the development environment ("Visual C ++").


After installing Visual Studio, you can proceed to install the plugin-sdk components (see [Настройка plugin sdk (подробная инструкция)](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-plugin-sdk-(%D0%BF%D0%BE%D0%B4%D1%80%D0%BE%D0%B1%D0%BD%D0%B0%D1%8F-%D0%B8%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F)).