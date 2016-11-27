- Go to [https://scottrice.github.io/Ice/](https://scottrice.github.io/Ice/) and click on the green download button

- Extract the Ice folder into your Documents folder 

- Open config.txt in your favorite text editor <b>I suggest [Notepad++](https://notepad-plus-plus.org/download/)</b>

- On line 10 find <b>ROMs Directory=</b> and add your Rom folder path. If you don't have one then it will make on inside the Ice folder

- Open emulators.txt, This is were you add the emulators you have. Use this format 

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

- Open consoles.txt, This is where you will be added the emulator names you used in the emulators.txt so it will run the emulator for your roms. You can add your own or use what is already there. 

example:

```
[Nintendo Gamecube]

nickname=Gamecube

emulator=Dolphin
```

- Shut down Steam

- Once you have that all configured go ahead and run the Ice.exe. It will make folders for the path you set in config.txt. Go ahead and add the roms to the subfolders it makes and then run Ice.exe and it should add them to steam. 

- Launch Steam
 


