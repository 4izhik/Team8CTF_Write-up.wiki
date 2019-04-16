# Flappy Bird (100)

Можно сутками набивать очки, а можно просто получить флаг. Можешь?

Приложение: [Ссылка на игру](https://team8ctf.tk/files/afcc0909a1202c6e0666823b65d27af6/game.html)
___
Открыв вложение мы видим html страницу с игрой. 

<a href="https://ibb.co/9ZvnkB1"><img src="https://i.ibb.co/jJ5hPqQ/image.png" alt="image" border="0"></a>

Сразу заглянем в исходники, в которых обнаруживаем js код. 

<a href="https://ibb.co/HHFKsPK"><img src="https://i.ibb.co/4VmFGSF/image.png" alt="image" border="0"></a>

Видим, что объявление переменных записано в hex, но это ложный след. Расшифровав те данные мы сможем получить флаг,
но от другого CTF. 

<a href="https://ibb.co/wN0HPzT"><img src="https://i.ibb.co/TBvX7gZ/image.png" alt="image" border="0"></a>

Чтобы получить флаг в данном задании нужно немного покопаться в исходниках.

Все функции и переменные js обфусцированы, кроме одной

<a href="https://ibb.co/RgNp9LB"><img src="https://i.ibb.co/8mbD0Fd/image.png" alt="image" border="0"></a>

Записано выражение в hex, декодируем данную строку в ASCII и получаем флаг.

<a href="https://ibb.co/3c0XX9Q"><img src="https://i.ibb.co/NKLhhdb/image.png" alt="image" border="0"></a>
___
Флаг: team8{j4v4_scr1p7_k1ddy}