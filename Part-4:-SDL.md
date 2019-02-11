<h1>Step 18: SDL time</h1>
It's time to add a graphic user interface. There are a lot of different cross-platform window libraries. Personally, I like <a href="https://github.com/ocornut/imgui">imgui</a>, but my students somehow prefer SDL, so I am linking with it. The goal for this step is very simple: create a window and display the image from the previous step:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/018.png"/>

You can see the <a href="https://github.com/ssloy/tinyraycaster/commit/152b4778206c6931d2d75a81fae59bc6c82189a9">modifications here</a>. 

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/152b4778206c6931d2d75a81fae59bc6c82189a9)

<h1>Step 19: event handling and cleaning</h1>
Event handling is a piece of cake, I won't describe it. After linkage with SDL I have removed the dependency on stb_image.h. STB libraries are stunningly beautiful, but the compile time is abusive.

The source code for the 19th step is <a href="https://github.com/ssloy/tinyraycaster">the newest code in this repository</a>. 

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/ssloy/tinyraycaster/tree/152b4778206c6931d2d75a81fae59bc6c82189a9)
Note how Gitpod is awesome, it allows to run SDL2 games directly in the browser!

A typical execution of the code looks something like this (click on the image for a youtube video):

[![TinyRayCaster](https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/017.png)](https://youtu.be/zPIVTqVilCM)

<h1>Conclusion</h1>

As I write this text, the repository contains mere 486 lines of code:

```sh
haqreu@daffodil:~/tinyraycaster$ cat *.cpp *.h | wc -l
486
```

I intentionally did not polish the source code, throwing at you my dirty laundry. Yup, that's what my code looks like (and I'm not the only one). One Saturday morning I just sat down and wrote this :)

I didn't make a completed game, my goal is to give an initial impulse to your fantasy. Write your own code, it be better than mine for sure. Share your code, share your ideas, send pull requests.
