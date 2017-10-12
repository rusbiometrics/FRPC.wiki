1. Загружаем и устанавливаем 64-х разрядную свободную версию интегрированной среды разработки  [MS Visual Studio Community 2015](https://imagine.microsoft.com/en-us/Catalog/Product/101)

2. Загружаем и устанавливаем свободную утилиту для автоматизации процесса сборки [CMake-gui](https://cmake.org/download/), версии 3.5.1 или выше

3. Загружаем и устанавливаем свободную версию библиотеки [Qt](https://info.qt.io/download-qt-for-application-development), версии 5.8 или выше

3.1 Необходимо установить версию библиотеки для системы сборки MS Visual Studio 2015x64

3.2 Так же необходимо разрешить установку интегрированной среды разработки Qt Creator

4. Загружаем и устанавливаем программу для контроля и учёта версий [git](https://desktop.github.com/) 

5. Устанавливаем библиотеку [Opencv 3.3.0](https://github.com/opencv/opencv/releases/tag/3.3.0-rc)

5.1 Загружаем исходный код библиотеки из публичного [репозитория](https://github.com/opencv/opencv.git). Запускаем оболочку Git Shell и вводим команды:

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

5.2 Запускаем утилиту CMake, вводим расположение загруженных исходников Opencv (первая строка) и расположение сборочных файлов (вторая строка) как показано на рисунке, нажимаем кнопку "Configure"

[[images/Cmake.png]]

5.3 В диалоге выбора инструментов сборки выбираем MS Visual Studio 2015x64

[[images/Cmake_build_tools.png]]

5.4 После окончания конфигурации заходим в пункт "MAKE" и выставляем тип сборки и путь установки как показано на рисунке

[[images/Cmake_configurations.png]]

5.5 Ещё раз нажимаем кнопку "Configure", после окончания конфигурации нажимаем кнопку "Generate"

5.6 Запускаем MS Visual Studio Community 2015. Открываем проект C:\Programming\3rdParties\opencv330\build_msvc14x64\ALL_BUILD.vcxproj. Запускаем сборку как показано на рисунке

[[images/msvc_build_opencv.png]]

ждём окончания сборки

5.7 Когда библиотека Opencv будет собрана, необходимо её установить, для этого в дереве проекта заходим в группу CMakeTargets, находим цель INSTALL, правой кнопкой мыши вызываем контекстное меню и выбираем пункт Build. Ждём окончания установки 

6. Собираем программы проекта SVT на примере SVTest

6.1 Загружаем исходный код проекта, для этого запускаем оболочку Git Shell и вводим команды:

````
cd C:\Programming
git clone https://pi-null-mezon@bitbucket.org/pi-null-mezon/svt.git SVT
cd C:\Programming\SVT
git clone https://github.com/TadasBaltrusaitis/OpenFace.git
git clone https://github.com/rusbiometrics/FRPC.git
git clone https://github.com/rusbiometrics/VRPC.git
````
для загрузки с ресурса bitbucket.org потребуется авторизация пользователя

6.2 Этот шаг требуется только для сборки SVTSort и SVTConfuse.

6.2.1 Собираем библиотеку OpenFace. Открываем в MS Visual Studio Community 2015 проект C:\Programming\SVT\OpenFace\OpenFace.vcxproj

6.2.2 В дереве проекта находим группу Executables, в группе находи цель FeatureExtraction, в контекстном меню выбираем пункт Build. Ждём окончания сборки 

6.3 Собираем проект SVTest

6.3.1 Запускаем Qt Creator, открываем проект nullimplfrpc11.pro (входит в состав проекта FRPC), вызываем последовательно команды qmake и build. Ждём окончания процесса сборки

6.3.2 Открываем проект SVTest.pro, вызываем последовательно команды qmake и build. Ждём окончания процесса сборки, запускаем проект на исполнение при помощи нажатия на кнопку "Run" как показано на рисунке

[[images/qt_svtest.png]]

6.3.3 Делаем тестовый прогон программы SVTest на тестовой выборке (пример тестовой выборки есть в репозитории SVT в субдиректории Resources/Testdata_face), получаем что-то похожее на это

[[images/win_svtest.png]]

7. Процесс сборки закончен