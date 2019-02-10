under construction

<h1>Этап 13: рисуем монстров на карте</h1>
Что такое монстр в нашей игре? Это его координаты и номер текстуры:

<source lang="cpp">
struct Sprite {
    float x, y;
    size_t tex_id;
};

[..]

std::vector<Sprite> sprites{ {1.834, 8.765, 0}, {5.323, 5.365, 1}, {4.123, 10.265, 1} };
</source>
Определив несколько монстров, для начала просто отрисуем их на карте:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/013.png"/>

Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/323e3f7c24e220260ef651ecf039b1ffce1d0cda">можно посмотреть тут</a>. 
<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/323e3f7c24e220260ef651ecf039b1ffce1d0cda"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 14: чёрные квадраты вместо монстров в 3Д</h1>
Теперь будем рисовать спрайты в 3Д окошке. Для этого нам нужно определить две вещи: положение спрайта на экране и его размер. Вот так выглядит функция, рисующая чёрный квадратик на месте каждого спрайта:

<source lang="cpp">
void draw_sprite(Sprite &sprite, FrameBuffer &fb, Player &player, Texture &tex_sprites) {
    // absolute direction from the player to the sprite (in radians)
    float sprite_dir = atan2(sprite.y - player.y, sprite.x - player.x);
    // remove unnecessary periods from the relative direction
    while (sprite_dir - player.a >  M_PI) sprite_dir -= 2*M_PI; 
    while (sprite_dir - player.a < -M_PI) sprite_dir += 2*M_PI;

    // distance from the player to the sprite
    float sprite_dist = std::sqrt(pow(player.x - sprite.x, 2) + pow(player.y - sprite.y, 2)); 
    size_t sprite_screen_size = std::min(2000, static_cast<int>(fb.h/sprite_dist));
    // do not forget the 3D view takes only a half of the framebuffer, thus fb.w/2 for the screen width
    int h_offset = (sprite_dir - player.a)*(fb.w/2)/(player.fov) + (fb.w/2)/2 - sprite_screen_size/2;
    int v_offset = fb.h/2 - sprite_screen_size/2;

    for (size_t i=0; i<sprite_screen_size; i++) {
        if (h_offset+int(i)<0 || h_offset+i>=fb.w/2) continue;
        for (size_t j=0; j<sprite_screen_size; j++) {
            if (v_offset+int(j)<0 || v_offset+j>=fb.h) continue;
            fb.set_pixel(fb.w/2 + h_offset+i, v_offset+j, pack_color(0,0,0));
        }
    }
}
</source>
Давайте разбираться, как она работает. Вот схема:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/sprite.png"/>

В первой строчке мы считаем абсолютный угол sprite_dir (угол между направлением от игрока к спрайту и осью абсцисс). Относительный угол между спрайтом и направлением взгляда очевидно получается простым вычитанием двух абсолютных углов: sprite_dir - player.a. Расстояние от игрока до спрайта посчитать тривиально, а размер спрайта - простое деление размера экрана на расстояние. Ну, на всякий случай я обрезал двумя тысячами сверху, чтобы не получить гигантские квадраты (кстати, этот код запросто может поделить на ноль). h_offset и v_offset дают координаты верхнего левого угла спрайта на экране; затем простой двойной цикл заливает наш квадратик чёрным цветом. Проверьте с ручкой и бумажкой правильность вычисления h_offset и v_offset, в моём коммите (некритичная) ошибка, верить коду в статье :) Ну, и более свежий код в репозитории тоже уже исправлен. 

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/014.png"/>

Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/3d99cf0bb63a5a95a9868dbc1c1f011ace665c15">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/3d99cf0bb63a5a95a9868dbc1c1f011ace665c15"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 15: карта глубины</h1>
Чудо хороши наши квадратики, да только одна проблема: дальний монстр выглядывает из-за угла, а квадратик нарисован целиком. Как быть? Очень просто. Мы отрисовываем спрайты уже <b>после</b> того, как были нарисованы стены. Поэтому для каждого столбца нашего экрана нам известно расстояние до ближайшей стены. Сохраним эти расстояния в массив 512 значений, и передадим массив функции отрисовки спрайта. Спрайты же тоже рисуются столбец за столбцом, вот и будем для каждого столбца спрайта сравнивать расстояние до него со значением из нашего массива глубины.

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/015.png?2"/>
Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/ea577d67088656918a85911448b9539421a8f3e1">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/ea577d67088656918a85911448b9539421a8f3e1"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 16: проблема со спрайтами</h1>
Отличные получились монстры, не правда ли? А вот на этом этапе я не буду добавлять никакой функциональности, наоборот всё сломаю, добавив ещё одного монстра:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/016.png?2"/>
Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/f2db6b113af0151c06b65460d892531a3739a579">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/f2db6b113af0151c06b65460d892531a3739a579"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 17: сортировка спрайтов</h1>
В чём была проблема? Проблема в том, что у меня может быть произвольный порядок отрисовки спрайтов, и для каждого из них я сравниваю его расстояние со стенами, но никак не с другими спрайтами, вот и вылезло дальнее существо поверх самого ближнего. Можно ли адаптировать решение с картой глубин для отрисовки спрайтов? 

<spoiler>
Правильный ответ: "можно". А вот как? Пишите в комментариях.
</spoiler>
Я пойду другим путём, решив проблему тупо в лоб. Я просто буду рисовать все спрайты от самого далёкого к самому ближнему. То есть, я отсортирую спрайты по убыванию расстояния, и нарисую их в этом порядке.

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/017.png?2"/>
Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/63f1a5639a0f895da1c60e3698105f740f3aa319">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/63f1a5639a0f895da1c60e3698105f740f3aa319"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

