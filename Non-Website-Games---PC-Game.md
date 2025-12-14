**You Are Here:** [[Non-Website Games|Non-Website Games]] - [[PC Game|Non Website Games   PC Game]]

---

**Wiki page:** [Bella Sara PC](https://bellasara.wiki.gg/wiki/Bella_Sara_PC)

**Other References:** [https://web.archive.org/web/20090413011444/http://www.codemasters.com/games/index.php?gameid=2773](https://web.archive.org/web/20090413011444/http://www.codemasters.com/games/index.php?gameid=2773)

  

## Playing on PC (with no disk drive)

1. Download the zipped file from [Bella Sara Game Files](https://drive.google.com/drive/folders/1Vq1Mpld0A4NNqRQQ-1Bw4kUVirEBDsL7) and unzip it (backup link is here [nintendo/PC games](https://drive.google.com/drive/folders/1rjKMwIEoacCt59wlRXGgpkNE0Se8Jaai?usp=drive_link))

2. Navigate to Local Disc (C:) on your computer, find Program Files (x86) and paste the unzipped folder (Codemasters) directly into this folder. You will need admin privileges to do so.

3. To create the desktop shortcut, open the folders until you find the Bella Sara .exe file (likely just says Application next to it and has the game logo on it), right click, and hit Create Shortcut.

4. If the game keeps minimizing after opening, you may need to go into `[user folder]/AppData/Roaming/Bella Sara/` and open `settings.dat` in a text editor. The only setting you need to change is set `VM_WINDOW value="0"` to `VM_WINDOW value="1"`

  

## Playing on the Steam Deck (described by Otaku)

1. Install the game via Lutris. You can just choose `Add Game` and `Install a game with a Windows Executable` and from there the game will install.

2. Configure the game to point to the `DirectX9.0c` installer to install DirectX. This'll get the game properly set up.

    * To run the game without a CD, you'll need a no-cd patch for the game, most online downloads include one in the `Dino_R_0wnZ` folder. Just drag and drop the `BellaSara.exe` from that folder into where you just installed the games, usually in `Home/Games/bella-sara/drive_c/Program Files (x86)/Codemasters/Bella Sara/`.

    * Navigate to `Bella Sara/Win32/Videos` to delete the files in this folder. These particular startup videos aren't in the correct format and will result in the game crashing.

5. Configure the game in Lutris to point towards `BellaSara.exe` to start the game. As per the last step, it's currently pointing towards the `DirectX9.0c` installer. Just change the executable to `Home/Games/bella-sara/drive_c/Program Files (x86)/Codemasters/Bella Sara/BellaSara.exe`.

6. From this point you can start the game, but it'll only start one time for this moment. It'll crash any time after the first boot. This is because full-screen is totally broken for this game. To fix this, navigate to `Home/Games/bella-sara/drive_c/users/deck/AppData/Roaming/Bella Sara/` and open `settings.dat` inside of kwrite. The only setting you need to change is set `VM_WINDOW value="0"` to `VM_WINDOW value="1"` This'll force the game to start in Windowed Mode. From here, that'll not only make the game start consistently every time, but now the game runs in hardware accelerated mode allowing the game to run with Medium Graphics in 16:9@90hz.

  

## Modding the game

* Discussion about modding the game can be found in the \#modding channel on the North of North server\!
* [BeSaPCMod](https://github.com/Gridloch/BeSaPCMod) can add autumn journey cards, and/or change the horse textures into different horses
* [Bella Sara mod - new horse textures\!](https://www.youtube.com/watch?v=Q2IeQqFCp4g) changes the horse textures to variants of the current ones