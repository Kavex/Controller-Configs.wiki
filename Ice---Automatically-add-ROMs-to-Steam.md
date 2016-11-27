1. Go to [https://scottrice.github.io/Ice/](https://scottrice.github.io/Ice/) and click on the green download button

2. Extract the Ice folder into your Documents folder 

3. Open config.txt in your favorite text editor <b>I suggest [Notepad++](https://notepad-plus-plus.org/download/)</b>

4. On line 10 find <b>ROMs Directory=</b> and add your Rom folder path. If you don't have one then it will make on inside the Ice folder

5. Open emulators.txt, This is were you add the emulators you have. Use this format 

```
[emulator name here]

location=path here

command=%l %r

```
If you need an example for the above here is one 
```
[Dolphin]

location=C:\Program Files\Dolphin\dolphin.exe

command=%l --batch --exec=%r
```

Look here for more for information on how to add emulators [https://scottrice.github.io/Ice/emulators/](https://scottrice.github.io/Ice/emulators/)


