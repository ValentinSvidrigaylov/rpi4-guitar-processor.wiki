1. Assembled MIDI controller | Собранный MIDI контроллер

![DSC_0011](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/assets/73439701/9ff18ba1-a89d-426b-8162-3e5a2f820a60)
2. Schematic | Схематик

![image](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/assets/73439701/6610e8a2-3bb5-4cf9-99fd-0ab062d6cb59)

If you already have a MIDI controller or don't want to make one, just skip this step. For this controller, you need a Raspberry Pi Pico H/WH (or without header pin if you know what you are doing), 6 foot switches (without lock, or you should change the code a bit), 19 potentiometers, 2 MCP3008's, 1 full-sized foot switch (you will probably have to remodel this part), and 2 diodes. The code file is located [here](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/blob/main/code.py).

A bit of explanation:

There are three types of input devices:
1. Buttons
2. Foot switches (for foot switches with locks)
3. Knobs (potentiometers)

To add or remove an input, you need to add or remove a pin and a cc midi number to a corresponding array.
To make this controller, you also need a 3D printer or maybe a wood cutter to make a casing (1). Perhaps the first thing you want to do is assemble it on a breadboard for testing purposes. The schematic is shown above (2). All casing files are located [here](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/tree/main/stl/controller), for expression pedal I've used models from [here](https://www.instructables.com/DIY-Wah-Pedal/) and remodeled main case. For assembly, you need 4 M3x8 and 12 M3x12 screws (basically any screws between M3x6 and M3x14).

<hr/>

Если у вас уже есть MIDI контроллер или вы не хотите делать такой, просто пропустите этот шаг. Для этого контроллера вам понадобиться Raspberry Pi Pico H/WH (или без шлейфа пинов если вы знаете, что вы делаете), 6 ножных переключателей (без фиксации, или вам нужно немного изменить код), 19 потенциометров, 2 MCP3008, 1 полноразмерный ножной переключатель (вам скорее всего придётся перемоделировать эту деталь), и 2 диода. Файл кода расположен [здесь](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/blob/main/code.py).

Немного объяснения:

Есть 3 типа входных устройств:
1. Кнопки
2. Ножные переключатели (для ножных переключателей с фиксацией)
3. Потенциометры

Чтобы добавить или убрать вход, вам нужно добавить или убрать пин и cc midi число в/из соответсвующего массива.
Чтобы создать этот контроллер, вам также нужен 3D принтер или, возможно, резак по дереву чтобы сделать кейс (1). Вероятно, первая вещь, которую вы хотите сделать — это сбор контроллера на бредборде для тестирования. Схематик показан выше (2). Все файлы кейса расположены [здесь](https://github.com/ValentinSvidrigaylov/rpi4-guitar-processor/tree/main/stl/controller), для педали экспрессии я использовал модели [отсюда](https://www.instructables.com/DIY-Wah-Pedal/) и перемоделировал основной кейс. Для сборки вам понадобиться 4 M3x8 и 12 M3x12 винтов (вообще любых винтов между M3x6 и M3x14).