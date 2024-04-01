1. Assembled processor | Собранный процессор

![DSC_0008](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/assets/73439701/3e18d290-2221-433c-afe1-f90f3a767518)
![DSC_0009](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/assets/73439701/ed93f58d-db34-492e-a83a-7f4048bfc6db)

You can add and control effects from the touch screen, by mouse, or via a web interface. There are about 500 working effects (actually, there are about 550, but some of them are not working). Commands that are called on startup should be placed in the ~/.config/lxsession/LXDE/autostart file (the "@" before the command is for sudo). If you are not satisfied with performance, try commenting some lines in autostart; for example, the browser is taking pretty much gpu (Firefox is used for drag-and-drop). My Python files are located in ~/python, so you could easily modify them. You may encounter some bugs, like the browser starting with a static black rectangle after connecting a new device. Some of them are known, but if you don't find a description of this bug on wiki or if this bug is not minor, please submit a new issue.

Four buttons on the screen plate are used for these functions (left to right, top to bottom): 
1. Off Pi
2. Show an on-screen keyboard (virtual keyboard)
3. Previous pedalboard (bank)
4. Next pedalboard (bank)

Also, you probably want to print [a case for processor](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/tree/main/stl/processor) (1). This case is designed for the Arturia Minifuse 2, so you probably want to remodel it.

<hr/>

Вы можете добавлять и управлять эффектами при помощи тачскрина, мыши или веб интерфейса. Всего есть около 500 рабочих эффектов (номинально их около 550, но некоторые из них не работают). Команды, которые исполняются с запуском системы, должны быть помещены в файле ~/.config/lxsession/LXDE/autostart ("@" перед командой нужен для sudo). Если вам недостаточно вычислительных мощностей, попробуйте закомментировать некоторые строки в autostart, к примеру, браузер потребляет довольно много gpu (Firefox использован для drag-and-drop). Мои Python файлы расположены в ~/python, чтобы вы могли легко их модифицировать. Вы можете столкнуться с некоторыми багами, вроде того, что браузер запускается с статичным чёрным прямоугольником после подключения нового устройства. Некоторые из них известны, но если вы не находите его описания на вики или этот баг не минорный, пожалуйста, откройте новый issue. Четыре кнопки на панели экрана нужны для следующих функций (слева направо, сверху вниз):
1. Выключить плату
2. Показать клавиатуру на экране (виртуальную клавиатуру)
3. Предыдущий педалборд (банк)
4. Следующий педалборд (банк)

Также вы скорее всего можете захотеть распечатать [кейс для процессора](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/tree/main/stl/processor) (1). Этот кейс был сделан для Arturia Minifuse 2, так что вы, вероятно, захотите его перемоделировать.