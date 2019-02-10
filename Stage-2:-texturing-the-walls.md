under construction


<h1>Этап 9: загрузка файла текстур</h1>
Настало время разбираться с текстурами. Мне лениво самостоятельно писать загрузчик изображений, поэтому я взял прекрасную <a href="https://github.com/nothings/stb">библиотеку stb</a>. Я подготовил файл с текстурами для стен, все текстуры квадратные и упакованы в изображение по горизонтали:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/walltext.png"/>

На этом этапе я просто гружу текстуры в память. Чтобы проверить работоспособность написанного кода, просто рисую как есть текстуру с индексом 5 в левом верхнем углу экрана:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/009.png"/>
Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/f84ae5aac9bcbfbf9b031827141e368952ee99bf">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/f84ae5aac9bcbfbf9b031827141e368952ee99bf"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 10: рудиментарное использование текстур</h1>
Теперь я выкидываю случайно сгенерированные цвета и подкрашиваю мои стены, взяв левый верхний пиксель из соответствующей текстуры:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/010.png"/>
Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/df8fb12a3e1ff4327d963c237e4d4e8a42f260fe">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/df8fb12a3e1ff4327d963c237e4d4e8a42f260fe"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 11: текстурируем стены по-настоящему</h1>
А вот теперь настал долгожданный момент, когда мы наконец-то увидим кирпичные стены:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/011.png"/>

Основная идея очень простая: вот мы скользим вдоль текущего луча и останавливаемся в точке x,y. Давайте предположим, что мы остановились на "горизонтальной" стене, тогда y почти целочисленнен (не совсем, т.к. наш способ движения вдоль луча вносит небольшую ошибку). Давайте возьмём дробную часть от x и назовём её hitx. Дробная часть меньше единицы, следовательно, если мы умножим hitx на размер текстуры (у меня 64), то это нам даст столбец текстуры, который нужно нарисовать в этом месте. Осталось его растянуть до нужного размера и дело в шляпе:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/column-fetch.png"/>

В общем, идея крайне примитивная, но требует аккуратного исполнения, так как у нас есть ещё и "вертикальные" стены (те, у которых hitx будет близок к нулю [x целочисленный]). Для них столбец текстуры определяется hity, дробной частью от y. Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/8e221cbc89e523a60f4ff9915b94ad7abeef844b">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/8e221cbc89e523a60f4ff9915b94ad7abeef844b"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 12: время рефакторить!</h1>
На этом этапе я ничего нового не стал делать, просто занялся генеральной уборкой. До сего момента у меня был один гигантский (185 строк!) файл, и в нём стало трудно работать. Поэтому я его разбил на тучу мелких, к сожалению, попутно почти удвоив размер кода (319 строк), не добавив никакой функциональности. Но зато стало гораздо удобнее пользоваться, например, чтобы сгенерировать анимацию, достаточно сделать вот такой цикл:

<source lang="cpp">
    for (size_t frame=0; frame<360; frame++) {
        std::stringstream ss;
        ss << std::setfill('0') << std::setw(5) << frame << ".ppm";
        player.a += 2*M_PI/360;

        render(fb, map, player, tex_walls);
        drop_ppm_image(ss.str(), fb.img, fb.w, fb.h);
    }
</source>
Ну а вот результат:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/012.gif"/>
Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/80e6e4a815e6b17ad731d4c5bd9ca34698fe2cfe">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/80e6e4a815e6b17ad731d4c5bd9ca34698fe2cfe"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<h1>Продолжение следует... незамедлительно</h1>
На этой оптимистичной ноте я заканчиваю текущую половину моей простыни, вторая половина <a href="https://habr.com/ru/post/439720/">доступна тут</a>. В ней мы добавим монстров и слинкуемся с SDL2, чтобы можно было погулять в нашем виртуальном мире.