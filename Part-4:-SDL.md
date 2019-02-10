<h1>Step 18: SDL time</h1>
It's time to add a graphic user interface. There are a lot of different cross-platform window libraries. Personally, I like <a href="https://github.com/ocornut/imgui">imgui</a>, but my students somehow prefer SDL, so I am linking with it. The goal for this step is very simple: create a window and display the image from the previous step:

<img src="https://raw.githubusercontent.com/ssloy/tinyraycaster/master/doc/018.png"/>

You can see the <a href="https://github.com/ssloy/tinyraycaster/commit/152b4778206c6931d2d75a81fae59bc6c82189a9">modifications here</a>. I do not give gitpod links anymore, since SDL is not ready to run in a browser :(

<h1>Step 19: event handling and cleaning</h1>
Event handling is a piece of cake, I won't describe it. After linkage with SDL I have removed the dependency on stb_image.h. STB libraries are stunningly beautiful, but the compile time is abusive.

The source code for the 19th step is <a href="https://github.com/ssloy/tinyraycaster">the newest code in this repository</a>. A typical run of the code looks something like this:

<video>https://www.youtube.com/watch?v=zPIVTqVilCM</video>

<h1>Заключение</h1>
Мой код на данный момент содержит только 486  строк, и при этом я на них совершенно не экономил:

```sh
haqreu@daffodil:~/tinyraycaster$ cat *.cpp *.h | wc -l
486
```

Я не вылизывал свой код, намеренно вывалив грязное бельё. Да, я так пишу (и не я один). Одним субботним утром я просто сел и написал вот это :)

Я не стал делать законченную игру, моя задача - лишь придать начальный импульс для полёта вашей фантазии. Пишите ваш собственный код, он наверняка будет лучше моего. Делитесь вашим кодом, делитесь вашими идеями, шлите пулл реквесты.