Для создания нового плагина создайте новый проект Plugin-SDK в вашей IDE.

## Создание проекта Plugin-SDK

### Visual Studio

Выбрать в меню `Файл`>`Новый`>`Проект...` (англ. `File`>`New`>`Project...`).

#### Visual Studio 2015-...

В окне создания проекта выбрать категорию `Visual C++`>`Plugin-SDK`, и выбрать шаблон `Plugin-SDK Project`.

[![Img1](https://i.imgur.com/nlc60whl.png)](https://i.imgur.com/nlc60wh.png)

далее в окне Мастера Проекта Plugin-SDK настроить проект и завершить создание.

>! В процессе настройки можно использовать [Специальные переменные для Мастера создания проекта](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A1%D0%BF%D0%B5%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%BB%D1%8F-%D0%9C%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B0-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

[![Img2](https://i.imgur.com/Xf0lNjrl.png)](https://i.imgur.com/Xf0lNjr.png)

#### Visual Studio 2010-2013

В окне создания проекта выбрать категорию `Other languages`>`Visual C#`*>`Plugin-SDK`, и выбрать нужный шаблон Plugin-SDK (ASI/CLEO плагин, с поддержкой D3D/Limit Adjuster) и завершить создание.

>\* В Visual Studio 2010-2013 нет категории шаблонов C++, поэтому шаблоны Plugin-SDK находятся в категории C#

[![Img3](https://i.imgur.com/NKd2y4cl.png)](https://i.imgur.com/NKd2y4c.png)

### Code::Blocks

Выбрать в меню `File`>`New`>`Project...`. В окне создания проекта выбрать категорию `Plugin-SDK` и выбрать шаблон `Plugin-SDK Project`.

[![Img4](https://i.imgur.com/pOBwuWEl.png)](https://i.imgur.com/pOBwuWE.png)

>! Старайтесь не использовать символы пробела в путях проекта в Code::Blocks

далее в окне Мастера Проекта Plugin-SDK настроить проект и завершить создание.

>! В процессе настройки можно использовать [Специальные переменные для Мастера создания проекта](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A1%D0%BF%D0%B5%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%BB%D1%8F-%D0%9C%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B0-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

[![Img5](https://i.imgur.com/FOWbrV8l.png)](https://i.imgur.com/FOWbrV8.png)

## Сборка

Проект готов к сборке сразу же после создания.

Для сборки финальной версии плагина используйте режим выпуска (`Release`).

## См. также

[Установка среды разработки](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D1%81%D1%80%D0%B5%D0%B4%D1%8B-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D0%BA%D0%B8)

[Настройка plugin-sdk](https://github.com/DK22Pac/plugin-sdk/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-plugin-sdk)