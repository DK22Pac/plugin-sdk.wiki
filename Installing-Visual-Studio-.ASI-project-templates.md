#### How to use it
**1.** Put `Plugin-SDK`* folder to `\Documents\Visual Studio 2015\Templates\ProjectTemplates\`
![Img1](http://i.imgur.com/U4axpG6.png)

_* `Plugin-SDK` folder can be found at `plugin-sdk/extra/VS templates/`_

***

##### GTA San Andreas
**2.1** Download `GTASA.zip` and open it.

**2.2** Extract ProjectSA.vcxproj somewhere, open it with Notepad.

**2.3** With "Replace" command, replace all occurrences of `D:\Games\Grand Theft Auto - San Andreas\scripts\` with a path to your .asi plugins folder

##### GTA Vice City
**2.1** Download `GTAVC.zip` and open it.

**2.2** Extract ProjectVC.vcxproj somewhere, open it with Notepad.

**2.3** With "Replace" command, replace all occurrences of `D:\Games\Grand Theft Auto - Vice City\scripts\` with a path to your .asi plugins folder

***

**3.** With "Replace" command, replace all occurrences of `D:\Projects\plugin-sdk\` with a path to "plugin-sdk" folder on your disc.

**4.** Save a file and replace it in a .zip archive.
![Img2](http://i.imgur.com/oJalngi.png)

**5.** Restart Visual Studio if it was launched

After these steps, you'll see new templates in Visual C++/Plugin-SDK category.
![Img3](http://i.imgur.com/ns7jlRP.png)