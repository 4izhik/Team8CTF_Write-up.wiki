# Внутренности (1000)
### Я привык читать слева направо, а ты?

Приложение: [YmFzZTY0LgoK.jpg](https://team8ctf.tk/files/db0c7bb99bc19b87fba4eb7f35aeac30/YmFzZTY0LgoK.jpg)
____

Прогнав стегсолвом и не обнаружив ничего интересного, воспользуемся утилитой binwalk и посмотрим, что у нас лежит внутри.

<a href="https://ibb.co/f2ZCD3P"><img src="https://i.ibb.co/c1RNYW7/image.png" alt="image" border="0"></a>

Получаем дополнительный архив с картинкой

<a href="https://ibb.co/zGnkX7b"><img src="https://i.ibb.co/FgxP50J/look-down.jpg" alt="look-down" border="0"></a>

Стегсолв также нам тут не помощник, откроем картинку в hex редакторе, либо вытащим содержимое утилитой`strings`.

<a href="https://ibb.co/WP9tJZX"><img src="https://i.ibb.co/qWG5QK8/image.png" alt="image" border="0"></a>

В начале файла мы видим целый текст, который закодирован. Предположим, что это 



Видим вполне адекватный текст, который указывает нам на то, что флага тут нет, но вспомним текст задания, в котором говорится о направлении письма. Прочитаем сверху вниз и получим флаг
___
Флаг: 