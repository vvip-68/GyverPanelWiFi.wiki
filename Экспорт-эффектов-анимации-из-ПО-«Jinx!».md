# Пошаговая инструкция экспорта эффектов, созданных в программе «Jinx!»
## Шаг 1
Перейдите на сайт разработчиков [«Jinx!»](http://www.live-leds.de/downloads/) и скачайте приложение. 
Распакуйте архив с программой в отдельную папку. Запустите приложение

![Главное окно Jinx 2.4](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/001.png)

## Шаг 2
Откройте окно настроек матрицы  

![Меню Setup / Matrix options](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/002.png)  

и задайте размер рабочего поля в пикселях  

![Настройки матрицы](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/003.png)  

Размер должен соответствовать вашей матрице, которую вы используете в своем проекте

## Шаг 3
Настройте выходное устройство, в формате которого будут сохраняться созданные вами эффекты.  
В нашем случае программа должна создавать файлы для отображения в приложении управления матрицей **Glediator**  

Откройте окно настроек выходных устройств  

![Меню Setup / Output devices](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/004.png)  

![Output devices](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/005.png)  

Нажмите кнопку Add ("Добавить") для добавления нового устройства

![Add/Edit device](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/006.png)  

- В комбо-боксе "Device Type" выберите значение "Glediator"  
- Отметьте чекбокс "Redirect Output to File"
- Нажмите кнопку "Select"

![Select output file](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/006a.png)  

Выберите файл в который по умолчанию будет сохраняться анимация эффекта.  
Если файла еще не существует - введите название в строке "Имя файл" - файл будет создан при сохранении данных.  
Нажмите кнопку "Сохранить".  
Закройте окно создания устройства. Устройство создано и готово к работею

![Output device](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/007.png)  

## Шаг 4
Далее требуется указать конфигурацию вашей матрицы - тип (зигзаг или по строкам / по колонкам), угол подключения, где находится первый светодиод и направление из этого угла.  

Выберите в меню пункт настройки варианта подключения матрицы  

![Output patch](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/008.png)  

В открывшемся окне представлена схема матрицы, на которую должны выводиться эффекты.  
Красными представлены пиксели для которых еще не назначено соответствие светодиодам матрицы  
Укажите угол подключения матрицы, где находится первый светодиод.  

![Output patch](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/009.png)  

В комбобоксе "Patch Device" выберите созданное на предыдущем шаге устройство

![Output patch - Select Device](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/010.png)  

Нажмите кнопку "Fast patch"  

![Output patch - Select Device](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/011.png)  

1. Укажите размеры матрицы  
2. Выберите устройство  
3. Выберите порядок следования цветов в вашей ленте. Возможно с этим параметром придется поэкспериментировать, если в результате экспорта эффект отображается не теми цветами.
4. Выберите направление светодиодов из угла подключения матрицы

![Fast Patch](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/012.png)  

В комбобоксе "Patch Mode" доступны следующие варианты:

![Fast Patch](https://github.com/vvip-68/GyverPanelWiFi/blob/master/wiki/Jinx/013.png)  

- Linewise starting Top-Left - Левый верхний угол, параллельно по строкам слева направо
- Linewise starting Top-Right - Правый верхний угол, параллельно по строкам справа налево
- Linewise starting Bottom-Left - Левый нижний угол, параллельно по строкам слева направо
- Linewise starting Bottom-Right - Правый верхний угол, параллельно по строкам справа налево
- Snakelines starting Top-Left - Левый верхний угол, зигзаг направление вправо
- Snakelines starting Top-Right - Правый верхний угол, зигзаг направление влево
- Snakelines starting Bottom-Left - Левый нижний угол, зигзаг направление вправо
- Snakelines starting Bottom-Right - Правый нижний угол, зигзаг направление влево
- Columnwise starting Top-Left - Левый верхний угол, параллельно по колонкам сверху вниз
- Columnwise starting Top-Right - Правый верхний угол, параллельно по колонкам сверху вниз
- Columnwise starting Bottom-Left - Левый нижний угол, параллельно по колонкам снизу вверх
- Columnwise starting Bottom-Right - Правый нижний угол, параллельно по колонкам снизу вверх
- Snakecolumns starting Top-Left - Левый верхний угол, зигзаг, направление вниз
- Snakecolumns starting Top-Right - Правый верхний угол, зигзаг, направление вниз
- Snakecolumns starting Bottom-Left - Левый нижний угол, зигзаг, направление вверх
- Snakecolumns starting Bottom-Right - Правый нижний угол, зигзаг, направление вверх

Если направление и угол подключения матрицы выбраны неверно - эффект может отображаться зеркально, перевернутым или вообще без внятного рисунка, если перепутан угол подключения и ширина матрицы не равна ее высоте.



