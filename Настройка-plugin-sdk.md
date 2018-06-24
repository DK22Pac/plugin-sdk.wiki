## 1. Скопируйте репозиторий plugin-sdk на свой диск

Для скачивания репозитория необходимо установить [Git](https://git-scm.com) для Windows.

> ! Git можно установить во время установки Visual Studio, выбрав соответствующий пункт в установщике.

> ! Для Windows XP Git можно найти по ссылке https://github.com/git-for-windows/git/releases/tag/v2.10.0.windows.1

Запустите командную строку из места, где будет размещен репозиторий plugin-sdk

> ! Если вы используете plugin-sdk с Code::Blocks, репозиторий plugin-sdk надо разместить в корне какого-либо локального диска.

(либо перейдите в это место из командной строки), и выполните команду

`git clone https://github.com/DK22Pac/plugin-sdk.git`

Если вы планируете в дальнейшем работать с репозиторием (обновлять или вносить свои изменения), можно [использовать TortoiseGit](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-TortoiseGit-%D0%B4%D0%BB%D1%8F-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-%D1%81-plugin-sdk) для этих целей.

## 2. Настройте системные переменные и установите Мастер/Шаблоны Проекта

Запустите `installer-launcher.exe` в папке `plugin-sdk`.

![Img1](https://i.imgur.com/NcfhBOx.png)

> ! Если у вас есть проблемы с запуском приложений, использующих .NET Framework 4.0, вы можете попробовать запустить версию установщика, который использует .NET Framework 3.5. Для этого откройте папку `tools\installer` и запустите `PluginSdkWizardInstaller_fw3.5.exe`.

Настройте переменные среды plugin-sdk в разделе `Setup Plugin-SDK environment variables`. Обязательной является переменная `PLUGIN_SDK_DIR`. Более подробно о переменных можно узнать [здесь](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%9F%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D1%81%D1%80%D0%B5%D0%B4%D1%8B-plugin-sdk).

После установки переменной `PLUGIN_SDK_DIR` станет доступной установка дополнительных утилит для Visual Studio и Code::Blocks (нажмите кнопку в разделе `Install Plugin-SDK Wizard/Templates`).

После установки нажмите кнопку `Generate` в разделе `Generate Plugin-SDK solution/workspace`. После этого будет создано решение plugin-sdk.

## 3. Постройте решение plugin-sdk

Зайдите в папку `plugin-sdk` и откройте созданное решение (**plugin.sln** для Visual Studio, **plugin.workspace** для Code::Blocks). Постройте решение в режимах Release и Debug.

### Visual Studio

Выбираем режим построения (Release/Debug)

![Img5](http://i.imgur.com/EHUiQoQ.png)

И строим из меню: `Build` > `Build solution` (по умолчанию - `Ctrl+Shift+B`).

## См. также

[Установка среды разработки](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D1%81%D1%80%D0%B5%D0%B4%D1%8B-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D0%BA%D0%B8)

[Создание нового плагина в plugin-sdk](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BD%D0%BE%D0%B2%D0%BE%D0%B3%D0%BE-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%B0-%D0%B2-plugin-sdk)