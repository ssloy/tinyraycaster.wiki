<h1>Step 9: loading the textures</h1>
It's time to work with textures. I'm lazy to write my own image loader, so I took the very nice <a href="https://github.com/nothings/stb">stb</a> library. I prepared a file with wall textures; all textures are square images packed in the file horizontally:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/walltext.png"/>

At this step, I'm just loading textures in the memory. In order to check that the code is working properly, I just draw a texture with index 5 in the upper left corner of the screen:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/009.png"/>

You can see the <a href="https://github.com/ssloy/tinyraycaster/commit/f84ae5aac9bcbfbf9b031827141e368952ee99bf">modifications here</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/f84ae5aac9bcbfbf9b031827141e368952ee99bf"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Step 10: rudimentary use of textures</h1>
Now I throw away randomly generated colors, and draw my walls with the colors defined by the upper left pixel of corresponding textures:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/010.png"/>

You can see the <a href="https://github.com/ssloy/tinyraycaster/commit/df8fb12a3e1ff4327d963c237e4d4e8a42f260fe">modifications here</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/df8fb12a3e1ff4327d963c237e4d4e8a42f260fe"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Step 11: texturing the walls</h1>
And now it's time for us to finally see the brick walls:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/011.png"/>

The main idea is very simple: we slide along the ray we cast and we stop at the point `x,y`. Let us suppose for a moment that we have stopped at a "horizontal" wall. Then `y` is almost integer (up to an error caused by our ray marching). Let us take the fractional part of `x` and denote it `hitx`. The fractional part is less than 1; therefere, if we multiply it by the texture size (64 in my code), it will give us the corresponding column in the texture image. Then we stretch the column to the desired height and it is done:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/column-fetch.png"/>

The idea is quite basic, but it requires an accurate implementation: we also have "vertical" walls, i.e. the walls where the `hitx` will be close to zero (integer `x`). The texture column is defined by `hity` (fractional part of `y`) in this case. You can see the  <a href="https://github.com/ssloy/tinyraycaster/commit/8e221cbc89e523a60f4ff9915b94ad7abeef844b">modifications here</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/8e221cbc89e523a60f4ff9915b94ad7abeef844b"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>

<hr/>
<h1>Step 12: refactoring time!</h1>
At this step, I didn't implement anything new, I have just cleaned the code. Up until now, I had one giant (185 lines!) .cpp file. The file was quite dense and difficult to expand, that's why I broke it into a bunch of small files. Unfortunately, it doubles the code's size (319 lines), without adding any functionality. In exchange, it became more friendly to use. For example, to generate an animation, you just can make such a loop:

```c++
    for (size_t frame=0; frame<360; frame++) {
        std::stringstream ss;
        ss << std::setfill('0') << std::setw(5) << frame << ".ppm";
        player.a += 2*M_PI/360;

        render(fb, map, player, tex_walls);
        drop_ppm_image(ss.str(), fb.img, fb.w, fb.h);
    }
```

Here is the result:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/012.gif"/>

You can see the <a href="https://github.com/ssloy/tinyraycaster/commit/80e6e4a815e6b17ad731d4c5bd9ca34698fe2cfe">modifications here</a>. 

<a href="https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/80e6e4a815e6b17ad731d4c5bd9ca34698fe2cfe"><img src="https://gitpod.io/button/open-in-gitpod.svg" alt ="Open in Gitpod" /></a>
