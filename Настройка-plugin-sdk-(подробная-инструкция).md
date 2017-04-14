## 1. Установка програм для работы с репозиторием
Для обновления/изменения можно использовать специальные программы:

[Git](https://git-scm.com)

[TortoiseGit](https://tortoisegit.org)

Скачать `Git`, установить, скачать `TortoiseGit`, установить. После этого в контекстном меню Windows появятся новые элементы.

## 2. Копирование репозитория plugin-sdk на свой диск

Открываем страницу `plugin-sdk` на `github`, нажимаем кнопку `Clone or Download`, копируем ссылку:

![Img1](http://i.imgur.com/CdMvdeP.png)

Заходим в папку своих проектов (если там уже есть папка plugin-sdk - удаляем её), нажимаем `ПКМ`, далее `Git Clone`:

![Img2](http://i.imgur.com/LTKDVAc.png)

Если ссылка правильно скопировалась, то программа сама всё настроит:

![Img3](http://i.imgur.com/T2dizUI.png)

Нажать `ОК`, после загрузки - `Close`.

Теперь у вас будет папка-репозиторий plugin-sdk.

![Img4](http://i.imgur.com/pNlgHaz.png)

## 3. Построение plugin-sdk

Заходим в созданную папку (`plugin-sdk`), открываем файл plugin.sln. В Visual Studio откроется решение plugin-sdk. Выбираем режим сборки: `Release`:

![Img5](http://i.imgur.com/EHUiQoQ.png)

Строим проекты: нажимаем `F7`. Эта операция займёт кое-какое время.

Переключаемся в режим сборки `Debug`, и ещё раз строим проекты - нажимаем `F7`.

## 4. Установка шаблонов проектов

1) Открываем приложение `plugin-sdk-project-wizard.exe` в папке `plugin-sdk\tools\plugin-sdk-project-wizard`

2) Настраиваем параметры

![Img1](http://i.imgur.com/uy0mdRv.png)

Заполнять все параметры не обязательно.
Например, если вы не планируете создавать CLEO-плагины - не нужно указывать пути к папке CLEO SDK и выходную папку для CLEO-плагинов.
Или же, если вы планируете создавать плагины только для GTA San Andreas, - можете смело оставлять вкладки "Vice City" и "GTA III" незаполненным.

3) Нажать кнопку `Generate`

Созданные шаблоны будут размещены в папках "ASI" (.asi-плагины) и "CLEO" (.cleo-плагины) в папке "Plugin-SDK"

Теперь мы можем создавать проекты ASI/CLEO плагинов в Visual Studio.

![Img2](http://i.imgur.com/eaPCFV4.png)

Более подробно о создании новых плагинов: <...>

Подробно об обновлении plugin-sdk и внесении своих изменений: [Обновление plugin sdk и внесение своих изменений](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%9E%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-plugin-sdk-%D0%B8-%D0%B2%D0%BD%D0%B5%D1%81%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D0%B2%D0%BE%D0%B8%D1%85-%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B9)