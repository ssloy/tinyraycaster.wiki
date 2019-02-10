So, I start with a bare C++ compiler, nothing else. I break the code into steps; as in my previous articles on graphics, I adhere to the rule "one step = one commit". Github offers a very nice way to highlight changes made with every commit.

<h1>Step 1: Saving an image to disk</h1>
Okay, here we go. We're still a long way from the GUI, so first we'll just save pictures to disk. Altogether, we need to be able to store an image in the computer's memory and save it to disk in a standard format. I want to get a file like this one:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/001.png" />

The full C++ code for this step <a href="https://github.com/ssloy/tinyraycaster/commit/90b7cfb0f2e715219f81836b8b3130a5f54c3ef2">is available in this commit</a>, it is short, so let us list it here:

```c++
#include <iostream>
#include <fstream>
#include <vector>
#include <cstdint>
#include <cassert>

uint32_t pack_color(const uint8_t r, const uint8_t g, const uint8_t b, const uint8_t a=255) {
    return (a<<24) + (b<<16) + (g<<8) + r;
}

void unpack_color(const uint32_t &color, uint8_t &r, uint8_t &g, uint8_t &b, uint8_t &a) {
    r = (color >>  0) & 255;
    g = (color >>  8) & 255;
    b = (color >> 16) & 255;
    a = (color >> 24) & 255;
}

void drop_ppm_image(const std::string filename, const std::vector<uint32_t> &image, const size_t w, const size_t h) {
    assert(image.size() == w*h);
    std::ofstream ofs(filename);
    ofs << "P6\n" << w << " " << h << "\n255\n";
    for (size_t i = 0; i < h*w; ++i) {
        uint8_t r, g, b, a;
        unpack_color(image[i], r, g, b, a);
        ofs << static_cast<char>(r) << static_cast<char>(g) << static_cast<char>(b);
    }
    ofs.close();
}

int main() {
    const size_t win_w = 512; // image width
    const size_t win_h = 512; // image height
    std::vector<uint32_t> framebuffer(win_w*win_h, 255); // the image itself, initialized to red

    for (size_t j = 0; j<win_h; j++) { // fill the screen with color gradients
        for (size_t i = 0; i<win_w; i++) {
            uint8_t r = 255*j/float(win_h); // varies between 0 and 255 as j sweeps the vertical
            uint8_t g = 255*i/float(win_w); // varies between 0 and 255 as i sweeps the horizontal
            uint8_t b = 0;
            framebuffer[i+j*win_w] = pack_color(r, g, b);
        }
    }

    drop_ppm_image("./out.ppm", framebuffer, win_w, win_h);

    return 0;
}
```

If you don't have a compiler on your computer, it's not a problem. If you have a guithub account, you can view, edit and run the code (sic!) in one click in your browser.

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/90b7cfb0f2e715219f81836b8b3130a5f54c3ef2"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

When you open this link, gitpod creates a virtual machine for you, launches VS Code, and opens a terminal on the remote machine. In the command history (click on the console and press the up key) there is a complete set of commands that allows you to compile the code, launch it and open the resulting image.

So, what do you need to understand in this code? First, I store colors in a four-byte integer type uint32_t. Each byte represents a component R, G, B or A. The pack_color() and unpack_color() functions allow you to work with color channels.

Next, I store a two-dimensional picture in a normal one-dimensional array. To acces a pixel with coordinates (x,y) I don't write image[x][y], but I write image[x + y*width]. If this way of packing two-dimensional information into a one-dimensional array is new for you, you need to take a pencil right now to make this perfectly clear, because the project is full of such things. For me personally, this calculation does not even reach the brain, it is processed directly in the spinal cord.

Finally a dooble loop sweeps the picture and fills it with a color gradient. The image is dropped to the disk in .ppm file format.

<hr/>
<h1>Step 2: draw the map</h1>
We need a map of our world. At this step I just want to define the data structure and draw a map on the screen. That's how should look like:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/002.png"/>

Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/c6a12066bffdaf09e0fb68551e9eaea995fdab49">можно посмотреть тут</a>. Там всё просто: я захардкодил карту в одномерный массив символов, определил функцию отрисовки прямоугольника, да прошёлся по карте, отрисовав каждую клеточку.

Напоминаю, что вот эта кнопка даст запустить код прямо на этом этапе:

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/c6a12066bffdaf09e0fb68551e9eaea995fdab49"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 3: добавляем игрока</h1>
Что нам нужно, чтобы уметь нарисовать игрока на карте? GPS координат достаточно :)

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/player1.png"/>

Добавляем две переменные x и y, и отрисовываем игрока в соответствующем месте:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/003.png"/>

Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/68d2cd560e1fa6b8a8850a55cdf19ff3f34f1b03">можно посмотреть тут</a>. Про гитпод больше напоминать не буду :)

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/68d2cd560e1fa6b8a8850a55cdf19ff3f34f1b03"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 4: виртуальный дальномер aka трассировка первого луча</h1>
Помимо координат игрока нам неплохо было бы ещё знать, в каком направлении он смотрит. Потому добавим ещё одну переменную player_a, которая даёт направление взгляда игрока (угол между направлением взгляда и осью абсцисс):

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/player2.png"/>

А теперь я хочу иметь возможность скользить вдоль оранжевого луча. Как это делать? Предельно просто. Давайте рассмотрим зелёный прямоугольный треугольник. Мы знаем, что cos(player_a) = a/c, и что sin(player_a) = b/c. 

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/player3.png"/>

Что будет, если я произвольно возьму значение c (положительное) и посчитаю x = player_x + c*cos(player_a) и y = player_y + c*sin(player_a)? Мы окажемся в фиолетовой точке; варьируя параметр c от нуля до бесконечности, мы можем заставить скользить эту фиолетовую точку вдоль нашего оранжевого луча, причём c - это расстояние от (x,y) до (player_x, player_y)!

Сердце нашего графического движка - это вот такой цикл:

```c++
   float c = 0;   
    for (; c<20; c+=.05) {
        float x = player_x + c*cos(player_a);
        float y = player_y + c*sin(player_a);
        if (map[int(x)+int(y)*map_w]!=' ') break;
   }
```

Мы двигаем точку (x,y) вдоль луча, если она натыкается на препятствие на карте, то прерываем цикл, и переменная c даёт расстояние до препятствия! Чем не лазерный дальномер?

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/004.png"/>

Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/9475f8d10d9d3a3e9eae04e4910f4f7f7cbccdd8">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/9475f8d10d9d3a3e9eae04e4910f4f7f7cbccdd8"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 5: сектор обзора</h1>
Один луч это прекрасно, но всё же наши глаза видят целый сектор. Давайте назовём угол обзора fov (field of view):

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/player4.png"/>

И выпустим 512 лучей (кстати, почему 512?), плавно заметая весь сектор обзора:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/005.png"/>
Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/e7a8b510aeefd3eb5fee981f5b3c4334835ce510">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/e7a8b510aeefd3eb5fee981f5b3c4334835ce510"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 6: 3Д!</h1>
А теперь ключевой момент. Для каждого из 512 лучей мы получили расстояние до ближайшего препятствия, так? А теперь давайте сделаем вторую картинку шириной (спойлер) 512 пикселей; в которой мы для каждого луча будем рисовать один вертикальный отрезок, причём высота отрезка обратно пропорциональна расстоянию до препятствия:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/006.png"/>

Ещё раз, это ключевой момент создания иллюзии 3Д, убедитесь, что вы понимаете, о чём идёт речь. Рисуя вертикальные отрезки, по факту, мы рисуем частокол, где высота каждого кола тем меньше, чем дальше он от нас находится:

<img src="https://upload.wikimedia.org/wikipedia/commons/d/d4/St_Fagans_Celtic_village_palisade.jpg"/>

Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/da2257985e6a9b97eaafc13ccf6578dc3fdb1959">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/da2257985e6a9b97eaafc13ccf6578dc3fdb1959"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 7: первая анимация</h1>
На этом этапе мы впервые рисуем что-то динамическое (я просто скидываю на диск 360 картинок). Всё тривиально: я изменяю player_a, отрисовываю картинку, сохраняю, изменяю player_a, отрисовываю, сохраняю. Чтобы было чуть веселее, я каждому типу клетки в нашей карте присвоил случайное значение цвета.

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/007.gif"/>
Внесённые изменения <a href="https://github.com/ssloy/tinyraycaster/commit/ff7d714453501de5aeac21607fc05b4c76fab5d7">можно посмотреть тут</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/ff7d714453501de5aeac21607fc05b4c76fab5d7"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Этап 8: коррекция "рыбьего глаза"</h1>
Вы обратили внимание, какой отличный эффект "рыбьего глаза" у нас получается, когда мы смотрим на стенку вблизи? Примерно вот так оно выглядит:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/cosine-correction_1.png"/>

Почему? Да очень просто. Вот мы смотрим на стенку:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/cosine-correction_2.png"/>

Для отрисовки нашей стены мы заметаем фиолетовым лучом наш синий сектор обзора. Возьмём конкретное значение направления луча, как на этой картинке. Длина оранжевого отрезка явно меньше длины фиолетового. Поскольку для определения высоты каждого вертикального отрезка, что мы рисуем на экране, мы делим на расстояние до преграды, рыбий глаз вполне закономерен. 

Скорректировать это искажение совсем несложно, <a href="https://github.com/ssloy/tinyraycaster/commit/35ed743b6f4fbe84b454edde5d04c1c5518bcbf0">посмотрите, как это делается</a>.  Пожалуйста, убедитесь, что вы понимаете, откуда там взялся косинус. Нарисовать схему на листочке сильно помогает.

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/008.gif"/>

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/35ed743b6f4fbe84b454edde5d04c1c5518bcbf0"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

