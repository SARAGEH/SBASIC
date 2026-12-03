# Staragol BASIC 2.1

Staragol BASIC is the line-numbered BASIC interpreter built into the desktop terminals in **Commissioners**. Use it to write small programs that display text, read keyboard input, and use the terminal’s text screen.

- [Language reference](LANGUAGE.md)
- [Current limits and compatibility](LANGUAGE.md#current-limits-and-compatibility)

## Your first program

At the Staragol DOS prompt, type `BASIC` and press Enter. At the `Ok` prompt, enter each line below and press Enter after each one. `RUN` starts the program.

```basic
10 CLS
20 LINE INPUT "What is your name? "; NAME$
30 PRINT "Hello, "; NAME$; "!"
40 FOR I = 1 TO 3
50 PRINT "Count:"; I
60 NEXT I
70 END
RUN
```

Entering a line with a number stores it. Entering the same number with new text replaces that line. Entering the number alone removes it. `LIST` displays the stored program. `SAVE "HELLO"` saves it on the terminal, and `LOAD "HELLO"` loads it again. In practice mode, named saves also go to your program library.

Press **Ctrl+C** to break a running program or cancel a wait for input. Type `SYSTEM` at `Ok` to return to DOS.

## Bundled programs

At `Ok`, use `LOAD "GUESS"` followed by `LIST` to read the number-guessing game, or enter `RUN "GUESS"` to play it. `SNAKE` demonstrates `INKEY$`, `SCREEN`, and cursor positioning. `ADVENT` demonstrates `DATA`, `READ`, and a text command loop. From DOS, `RUN GUESS`, `RUN SNAKE`, and `RUN ADVENT` launch them directly and return to DOS when they finish.

