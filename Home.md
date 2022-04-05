# The CanUseTimer wiki ![Logo](https://github.com/Samuel-de-Oliveira/CanUseTimer/blob/main/Images/CanUseTimerLogo.png)
---

<strong>Topics:</strong>
- [How to install](#how-install)
   - [Linux](#linux)
   - [Windows](#windows)
   - [Run directly source code](#Python)
- [How to use](#how-to-use)
   - [parameters](#parameters)
- [Timer settings](#timer-settings)
   - [modality](#modality)
   - [ask+2](#ask2)

---
## How to install
### Linux :penguin:
First you need to clone the project directory or download the tar.xz file [here](https://github.com/Samuel-de-Oliveira/CanUseTimer/releases/)
and extract the file, after this run the `install.sh` file. to run the file you have 2 ways:

- Some distros you can use double click in "install.sh" file and run
- Opening the terminal in the folder and digit: `sudo ./install.sh`

The file will move all files to /opt/ and create a execute in
/bin/ basically. After this the program only will run in terminal
emulator with command:

    sudo canusetimer

Need sudo because the program have a lib who need be super-user to
run for any reason, and yeah I hate this a lot!

### Windows
The program sadly don't have a official installer for windows, but
you can run only a execute of program in a .zip file To download
the .zip file needed you can click [here](https://github.com/Samuel-de-Oliveira/CanUseTimer-Terminal/releases/)

After downloaded you need to extract the file in a folder to program
and finally you have the execute file of program, it will run normally
if you do double click in file.

> :warning: Don't delete the setting.json file or the program don't will
work!

### Python
To run directly from source code you will need some tools to do this, them
are:

- Python (Version equal or higher than 3.7);
- Pip (Probably comes with the python install).

after have all tools you need first install all required library to program
start, to install type in your terminal or console:

    pip install -r requirements.txt

then now you can finally run with the follow command:

    python Main.py

---
## How to use
### Parameters
The program have only 2 parameters:

- --start or -s
- --help or -h

**--start or -s (canusetimer -s [modality])**

you will start a average of 5 and exit the program after.
If you don't digit the modality the program will chose the
modality from `setting.json` (Go to settings wiki for more
datails).

**--help or -h (canusetimer --help)** 

Show a help message to you.

---
## Timer settings
The program have a config file who you can configure somethings into.
The file is setting.json, it's located in:

- Linux: /opt/CanUseTimer/lib/setting.json
- Windows: Only the `setting.json` file in same directory of program.

The structure of file when opened with a text editor is:
```json
{
    "modality": "3x3",
    "ask+2": true
}
```
all these parameters can be edited only with a text editor, but some
parameters can be change in program too in setting window, without you
open the config file and you can broken something:wink:.

### "modality"
this parameter change the modality who you want to practice, the last
released version have only 3 modalities can be write:

- "3x3": 3x3x3 Rubik's cube;
- "2x2": 2x2x2 Rubik's cube;
- "4x4": 4x4x4 Rubik's cube;
- "5x5": 5x5x5 Rubik's cube;
- "6x6": 6x6x6 Rubik's Cube;
- "7x7": 7x7x7 Rubik's Cube;
- "pyra": Pyraminx puzzle;
- "skewb": Skewb puzzle.

when changed, the modality will change too the scrambler's format to
modality selected. This can be changed too in program without write
nothing.

### "ask+2"
This parameter only active or inactive the "+2 asker" window when the
timer is finished, like the photo:

![CanUseTimer running in i3 with ask+2 active](https://github.com/Samuel-de-Oliveira/CanUseTimer/blob/main/Images/wiki/Captura%20de%20tela_2021-09-18_17-32-41.png)

In the photo the "ask+2" is active (true) to inactive this function
you need to change the `true` to `false` like this: `"ask+2": false`.
This can be changed too in program without write nothing.