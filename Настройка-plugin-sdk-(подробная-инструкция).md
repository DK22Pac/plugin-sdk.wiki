## 1. Скопируйте репозиторий plugin-sdk на свой диск

Для скачивания репозитория необходимо установить [Git](https://git-scm.com) для Windows.

> ! Git можно установить во время установки Visual Studio (2015, 2017), выбрав соответствующий пункт в установщике.

> ! Для Windows XP Git можно найти по ссылке https://github.com/git-for-windows/git/releases/tag/v2.10.0.windows.1

Запустите командную строку из папки, в которой будет размещен размещен репозитроий plugin-sdk (либо перейдите в эту папку из командной строки), и выполните команду

`git clone https://github.com/DK22Pac/plugin-sdk.git`

Если вы планируете в дальнейшем работать с репозиторием (обновлять или вносить свои изменения), можно [использовать TortoiseGit](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-TortoiseGit-%D0%B4%D0%BB%D1%8F-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-%D1%81-plugin-sdk) для этих целей.

## 2. Настройте системные переменные и установите Мастер/Шаблоны Проекта

Запустите `installer-launcher.exe` в папке `plugin-sdk`.

## 3. Построение plugin-sdk

Заходим в папку `plugin-sdk`, открываем файл plugin.sln. В Visual Studio откроется решение plugin-sdk. Выбираем режим сборки: `Release`:

![Img5](http://i.imgur.com/EHUiQoQ.png)

Строим проекты: нажимаем `F7`. Эта операция займёт кое-какое время.

Переключаемся в режим сборки `Debug`, и ещё раз строим проекты - нажимаем `F7`.