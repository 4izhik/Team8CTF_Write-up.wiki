# Описание задачи:
**Снизу вверх (200)**

Ой, нам тут на паре рассказали про кодировки... Посмотри, что умею!

_Приложение:_ [файл](https://team8ctf.tk/files/15ce77ba6087fd2ebfad0860f266475b/Flag.txt)
___________________________________________________________________________________________________
В файле дана строка из нулей и единиц.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/MfbHDZ5/image.png" alt="image" border="0"></a>

Переведём из двоичной кодировки в 8-битную. Видим, что нам не хватает 1 символа, добавим 0 в начале, чтобы
получилась полная последовательность. 
Экспериментальным путём находим, что текст закодирован в UTF8.

<a href="https://ibb.co/vx2DBKk"><img src="https://i.ibb.co/SXqJx9B/image.png" alt="image" border="0"></a>

Получившаяся строка напоминает base32, конвертируем строку.

<a href="https://ibb.co/bvkCt8q"><img src="https://i.ibb.co/z2zBd0j/image.png" alt="image" border="0"></a>

А эта строка выглядит, как base64, декодируем её.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/ZVhmMG8/image.png" alt="image" border="0"></a>

Получаем флаг: team8{Oh_Very_VeRy_WeLL}