1. Загружаем и устанавливаем 64-х разрядную свободную версию интегрированной среды разработки  [MS Visual Studio Community 2015](https://imagine.microsoft.com/en-us/Catalog/Product/101)

2. Загружаем и устанавливаем свободную утилиту для автоматизации процесса сборки [CMake-gui](https://cmake.org/download/), версии 3.5.1 или выше

3. Загружаем и устанавливаем свободную версию библиотеки [Qt](https://info.qt.io/download-qt-for-application-development), версии 5.8 или выше

3.1 Необходимо установить версию библиотеки для системы сборки MS Visual Studio 2015x64

3.2 Так же необходимо разрешить установку интегрированной среды разработки Qt Creator

4. Устанавливаем библиотеку [Opencv 3.3.0](https://github.com/opencv/opencv/releases/tag/3.3.0-rc)

4.1 Загружаем исходный код библиотеки:

````
cmd >> cd C:\
cmd >> mkdir Programming
cmd >> cd Programming
cmd >> mkdir 3rdParties
cmd >> cd 3rdParties
cmd >> mkdir opencv330
cmd >> cd opencv330
cmd >> git clone https://github.com/opencv.git 
````
Ждём окончания процесса загрузки

4.2



5. Собираем проект SVTest...