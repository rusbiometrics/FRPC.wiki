1. Загружаем и устанавливаем 64-х разрядную свободную версию интегрированной среды разработки  [MS Visual Studio Community 2015](https://imagine.microsoft.com/en-us/Catalog/Product/101)

2. Загружаем и устанавливаем свободную утилиту для автоматизации процесса сборки [CMake-gui](https://cmake.org/download/), версии 3.5.1 или выше

3. Загружаем и устанавливаем свободную версию библиотеки [Qt](https://info.qt.io/download-qt-for-application-development), версии 5.8 или выше

3.1 Необходимо установить версию библиотеки для системы сборки MS Visual Studio 2015x64

3.2 Так же необходимо разрешить установку интегрированной среды разработки Qt Creator

4. Загружаем и устанавливаем программу для контроля и учёта версий [git](https://desktop.github.com/) 

4. Устанавливаем библиотеку [Opencv 3.3.0](https://github.com/opencv/opencv/releases/tag/3.3.0-rc)

4.1 Загружаем исходный код библиотеки из публичного [репозитория](https://github.com/opencv/opencv.git). Запускаем оболочку Git Shell и вводим команды:

````
 cd C:\
 mkdir Programming
 cd Programming
 mkdir 3rdParties
 cd 3rdParties
 mkdir opencv330
 cd opencv330
 git clone https://github.com/opencv.git 
````

ждём окончания процесса загрузки

4.2 Запускаем утилиту CMake, вводим расположение загруженных исходников Opencv (первая строка) и расположение сборочных файлов (вторая строка) как показано на рисунке, нажимаем кнопку "Configure"

[[images/Cmake.png]]

4.3 В диалоге выбора инструментов сборки выбираем MS Visual Studio 2015x64

[[images/Cmake_build_tools.png]]

4.4 После окончания конфигурации заходим в пункт "MAKE" и выставляем тип сборки и путь установки как показано на рисунке

[[images/Cmake_configurations.png]]

4.5 Ещё раз нажимаем кнопку "Configure", после окончания конфигурации нажимаем кнопку "Generate"

5. Собираем проект SVTest...