# Staragol BASIC 2.1

Staragol BASIC is the line-numbered BASIC interpreter built into the desktop terminals in **Commissioners**. Use it to write tools and games with text, graphics, sound, keyboard and mouse input, and files on the virtual drives.

- [Language reference](LANGUAGE.md)
- [Editing at the BASIC prompt](LANGUAGE.md#program-lines-and-the-ok-prompt)
- [Virtual disk and program files](LANGUAGE.md#virtual-disk-and-program-files)
- [Persistent player saves](LANGUAGE.md#persistent-player-saves)
- [Multi-file programs, functions, and chaining](LANGUAGE.md#multi-file-programs)
- [Shareable project disks](LANGUAGE.md#shareable-project-disks)
- [Frame timing, keyboard, and mouse](LANGUAGE.md#frame-timing-and-game-input)
- [Background tasks](LANGUAGE.md#background-tasks)
- [2D graphics and textures](LANGUAGE.md#2d-graphics-and-textures)
- [3D graphics](LANGUAGE.md#3d-graphics)
- [Programmable sound](LANGUAGE.md#programmable-sound)
- [Current limits and compatibility](LANGUAGE.md#current-limits-and-compatibility)
- [Finding and handling errors](LANGUAGE.md#reading-errors)

## Your first program

At the Staragol DOS prompt, type `BASIC` and press Enter. At the `Ok` prompt, enter each numbered line below, or paste the numbered listing with **Ctrl+V**. Type `RUN` separately to start it.

```basic
10 CLS
20 LINE INPUT "What is your name? "; NAME$
30 PRINT "Hello, "; NAME$; "!"
40 FOR I = 1 TO 3
50 PRINT "Count:"; I
60 NEXT I
70 END
```

Entering a line with a number stores it. Entering the same number with new text replaces that line. Entering the number alone removes it. `LIST` displays the stored program. `SAVE "HELLO"` saves it on the terminal, and `LOAD "HELLO"` loads it again. In practice mode, named saves also go to your program library.

Press **Ctrl+C** to break a running program or cancel a wait for input. Type `SYSTEM` at `Ok` to return to DOS.

## Edit your program

At `Ok`, try `EDIT 30`. Use the arrow keys to change the greeting, then press **Enter** to store the line. Type `UNDO` to restore the previous version, or `FIND "NAME$"` to find where the name is used. Enter `FIND` again to see the next match. When an error stops a program, bare `EDIT` recalls the line that failed.

Use `MERGE "OTHER.BAS"` to bring lines from another saved program into the current listing. The incoming text replaces matching line numbers, so check both listings before combining them.

## Bundled programs

At `Ok`, use `LOAD "GUESS"` followed by `LIST` to read the number-guessing game, or enter `RUN "GUESS"` to play it. `SNAKE` demonstrates `INKEY$`, `SCREEN`, and cursor positioning. `ADVENT` demonstrates `DATA`, `READ`, and a text command loop. From DOS, `RUN GUESS`, `RUN SNAKE`, and `RUN ADVENT` launch them directly and return to DOS when they finish.

Use `RUN MAZE3D` at DOS or `RUN "MAZE3D"` at `Ok` for a walkable 3D example. The arrow keys move and turn, **E** opens the door, and **Q** quits.

