# Бинарная прогулка (500)
### Сидоров шёл-шёл, да цветочек нашёл 🌼
_Приложение_: ![flower.jpg](https://team8ctf.tk/files/b27b17fb2cc7b8d04b3ec92db8d94956/flower.jpg)
___
Дана картинка с цветком. Посмотрим, нет ли внутри вложенных файлов. Для этого воспользуемся утилитой binwalk.

<a href="https://ibb.co/nBy7b9T"><img src="https://i.ibb.co/Lryx8mM/image.png" alt="image" border="0"></a>

Вытащим оттуда картинку и архив. Архив под паролем и название текстового файла flag.txt внутри недвусмысленно намекает на его содержимое. Посмотрим содержимое картинки, вероятно в ней содержится ключ.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/xMrQ65P/P.png" alt="P" border="0"></a>

На картинке у гистограммы 2 положения: верхнее и нижнее. Попробуем записать их в виде 1 и 0.
110001 1101000 1110100 1101110 1110100 1000110 1001011 110001 1011111
А полученные значения декодировать в ASCII

<a href="https://imgbb.com/"><img src="https://i.ibb.co/34vqqdQ/image.png" alt="image" border="0"></a>

Пробуем открыть архив - неудача. Правильным вектором решения будет предположить, что в картинке была зашифрована маска пароля и нам необходимо составить словарь и перебрать пароль к архиву по нему.

Процесс составления словаря описывать подробно не буду, скажу лишь, что воспользовался утилитой Crunch с данной командой.

`crunch 9 9 1htntFK1_ -o /root/Desktop/Crypto200team8.txt`

А подобрать пароль поможет нам утилита fcrackzip, спустя несколько минут она выдаст нам пароль к архиву: 

`fcrackzip -u -D -p /root/Desktop/Crypto200team8.txt /root/Desktop/_flower.jpg.extracted/hmmm.zip`

<a href="https://ibb.co/Pc7pprw"><img src="https://i.ibb.co/QP2BBJr/image.png" alt="image" border="0"></a>

Вводим пароль к архиву и открываем текстовый файл, в котором лежит флаг.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/pfbkFR7/image.png" alt="image" border="0"></a>
____
Флаг: team8{An0thEr_po1Nt_for_T3e_TEAM}