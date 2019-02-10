<h1>Step 13: draw monsters on the map</h1>
What a monster is? It can be represented by coordinates and a texture id:

```c++
struct Sprite {
    float x, y;
    size_t tex_id;
};

[..]

std::vector<Sprite> sprites{ {1.834, 8.765, 0}, {5.323, 5.365, 1}, {4.123, 10.265, 1} };
```

Having defined few monsters, let us draw them on the map:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/013.png"/>

You can see the <a href="https://github.com/ssloy/tinyraycaster/commit/323e3f7c24e220260ef651ecf039b1ffce1d0cda">modifications here</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/323e3f7c24e220260ef651ecf039b1ffce1d0cda"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Step 14: black squares as a placeholder</h1>
Now we will draw sprites in our 3D viewport. For each sprite we need to compute two things: its position on the screen and its size. This function draws a black square on the screen for each sprite:

```c++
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
```

Let us break it down. First, start with this drawing:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/sprite.png"/>

In the very first line of our function we compute the angle `sprite_dir`. It is an absolute angle, angle between the direction from the player to the sprite and the x axis. The relative angle between the player's gaze direction and the sprite is easy to compute with a simple subtratcion: `sprite_dir - player.a`. The distance from the player to the sprite is trivial to compute, and the sprite screen size can be obtained as a simple division by the distance. I clamped the max sprite size by 2000 pixels, otherwise nothing prevents the squares to be HUGE. By the way, nothing prevents this code to divide by zero. `h_offset` and `v_offset` give screen coordinates of the upper left corner of the sprite. To draw the sprite we need a simple double loop.

Take a pencil and check all the computations. By the way, the commit contains an (non-critical) bug; this text is correct. The bug was also fixed in the repository with later commits. 

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/014.png"/>

You can see the <a href="https://github.com/ssloy/tinyraycaster/commit/3d99cf0bb63a5a95a9868dbc1c1f011ace665c15">modifications here</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/3d99cf0bb63a5a95a9868dbc1c1f011ace665c15"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Step 15: depth map</h1>
Our squares are miraculously good, if not for one problem: the farthes monster hides behind the wall, while the black square is drawn entirely. How to fix that? Very simple. We draw sprites *after* the walls have been drawn. Therefore, for each column of our screen (each ray casted) we know the distance to the nearest wall. Let's save these distances into an `array[512]`. Later on, pass this array to the sprite drawing function. Sprites are also drawn column by column, thus for each sprite column we can compare the distance with the depth array.

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/015.png?2"/>

You can see the <a href="https://github.com/ssloy/tinyraycaster/commit/ea577d67088656918a85911448b9539421a8f3e1">modifications here</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/ea577d67088656918a85911448b9539421a8f3e1"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Step 16: one more problem with the sprites</h1>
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

