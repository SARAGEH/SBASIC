# Staragol BASIC language reference

This reference covers the Staragol BASIC 2.1 interpreter in Commissioners. See the [quick start](README.md#your-first-program) to enter and run your first program.

## Program lines and the `Ok` prompt

Programs are plain text. Each stored line starts with a number from `1` to `65529`. Lines run in ascending numeric order unless a statement changes control flow. Numbering by tens leaves room to insert lines. Use `:` between statements on the same line, and `REM` or `'` for a comment through the end of the line. Keywords and variable names are case-insensitive. String contents preserve case. Use spaces for indentation and token separation.

At `Ok`, **Ctrl+V** pastes a numbered listing into the current program. Matching line numbers are replaced. A rejected paste leaves the program intact.

Unnumbered statements such as `PRINT 2 + 3` run immediately. Use numbered lines for programs that span multiple lines. At the `Ok` prompt, the interpreter also recognizes these commands.

| Command | Behavior |
| --- | --- |
| `RUN`, `RUN 100`, `RUN "GUESS"` | Run from the first line, start at an existing line number, or load and run a named program. Each run resets variables, the `DATA` position, pending keys, delays, and the foreground color. |
| `LIST`, `LIST 100`, `LIST 100-200` | Show all lines, a single line, or an inclusive range. `LIST -200` and `LIST 100-` leave one end open. |
| `EDIT 100`, `EDIT` | Recall line 100 into the input field. With no number, recall the last line that raised an unhandled error. If the error was in an import, BASIC shows the filename and line to open. |
| `FIND "PLAYER"`, `FIND` | Show the first line containing the text, ignoring case. Enter `FIND` on its own to continue through the listing. |
| `UNDO` | Restore the listing and filename before the last edit, paste, delete, load, merge, or `NEW`. Keeps one change in memory. |
| `DELETE 100`, `DELETE 100-200` | Remove a line or an inclusive range from the program in memory. `DELETE 100-` removes line 100 onward. |
| `NEW` | Clear the current program, variables, and remembered filename. |
| `LOAD "NAME"` | Replace the program in memory with the named file. Use `LOAD "A:"` or `LOAD "B:"` for the program in that floppy bay. |
| `MERGE "NAME"` | Add the lines in a BASIC file to the current listing. Matching line numbers take the incoming text. A failed merge leaves the listing intact. |
| `SAVE "NAME"`, `SAVE` | Save the current program under a name, or reuse the remembered name. The program must contain at least one line. `SAVE "A:"` and `SAVE "B:"` overwrite the contents of the inserted program disk under its existing label. |
| `FILES`, `DIR` | List built-in, terminal-local, and available library programs. Use DOS `DIR A:` or `DIR B:` to inspect a floppy bay. |
| `SYSTEM`, `EXIT`, `QUIT` | Leave BASIC and return to Staragol DOS. In stored programs, use `SYSTEM`. |
| `CONT` | Reports `?CAN'T CONTINUE`. Start another run with `RUN`. |

When editing a line, use **Left**, **Right**, **Home**, **End**, **Delete**, and **Backspace**. Press **Enter** to store it. If you change its line number, the old line stays in the program until you delete it.

Use DOS 8.3 names for files and directories. The prompt normalizes names to uppercase and assumes the `.BAS` extension when it is omitted. `LOAD` and `SAVE` accept paths such as `C:\GAMES\MAZE.BAS`. A bare program name is searched in the current directory and can fall back to built-ins or the local practice library. In practice, a `.BAS` saved at the root of `C:` also goes to the player’s library. On the host, bundled programs live in `resources/basic/` and the local practice library in `programs/` under the game’s working directory.

## Virtual disk and program files

The terminal’s writable `C:` drive supports folders, relative paths, `.` and `..`. Files survive a terminal reboot within the running game. Use `DIR`, `CD`, `MD`, `RD`, `TYPE`, `COPY`, `REN`, and `DEL` at the DOS prompt. `RD` removes an empty directory. The DOS prompt displays the current directory.

In BASIC, `OPEN "LEVEL1.MAP" FOR INPUT AS #1` opens a text file beside the entry program, or in the current directory when run at `Ok`. Use `LINE INPUT #1, ROW$` to read a line, and `EOF(1)` to check for the end of the file. `OPEN "SAVE.DAT" FOR OUTPUT AS #2` prepares to replace a file, and `FOR APPEND` adds to it. Write with `PRINT #2, SCORE` and commit the result with `CLOSE #2`. A draft write is discarded if the program breaks or errors before closing it. Normal program completion closes open files.

For example, enter `MD GAMES` and `CD GAMES` at DOS, start `BASIC`, and run this listing to create a small level file:

```basic
10 OPEN "LEVEL1.MAP" FOR OUTPUT AS #1
20 PRINT #1, "#####"
30 PRINT #1, "#...#"
40 PRINT #1, "#####"
50 CLOSE #1
60 END
```

After `SYSTEM`, enter `TYPE LEVEL1.MAP` at DOS to view the file.

## Persistent player saves

Use `SAVEID "CREATOR.MYGAME"` in the main program to open that player’s persistent `S:` drive. Keep the same ID when you update the project, move it to another folder, or install it from a new floppy. Use a distinct ID for each game. The ID is case-insensitive and supports up to 32 letters, digits, dots, hyphens, and underscores.

`S:` supports `OPEN`, `LINE INPUT #`, `PRINT #`, `EOF`, and `CLOSE` with DOS 8.3 filenames. `FILEEXISTS("S:SLOT.DAT")` returns `-1` when the slot exists and `0` when it is missing. `CLOSE` and normal program completion save pending writes. A break or error discards writes that the program still has open.

The save files live in `programs/saves/` on the player’s computer, including when the game is run on a multiplayer host. In multiplayer, open the terminal when the program first uses `SAVEID`. The program waits for the player’s computer to confirm each save. `PACK` reads project files from `C:`, so an `S:` save stays with the player when they share a floppy.

This program prints `VISIT 1` on its first run and counts up on later runs, including after a restart.

```basic
10 SAVEID "CREATOR.COUNTER"
20 IF NOT FILEEXISTS("S:COUNT.DAT") THEN 60
30 OPEN "S:COUNT.DAT" FOR INPUT AS #1
40 LINE INPUT #1, A$ : CLOSE #1
50 N = VAL(A$)
60 N = N + 1
70 OPEN "S:COUNT.DAT" FOR OUTPUT AS #1
80 PRINT #1, N : CLOSE #1
90 PRINT "VISIT"; N
100 END
```

## Multi-file programs

Use `IMPORT` to load named routines from other `.BAS` files on the terminal’s virtual `C:` drive. The interpreter resolves imports before running the first statement. Import paths are relative to the file containing the `IMPORT` declaration. Relative `OPEN` and `TEXTURE LOAD` or `TEXTURE SAVE` paths resolve from the entry program’s directory.

| Syntax | Behavior |
| --- | --- |
| `IMPORT "MENU.BAS" AS MENU` | Give another source file an alias. Put this on its own numbered line outside any `SUB`. |
| `SUB GREET(NAME$)` / `END SUB` | Declare a named routine. Put each declaration on its own numbered line. Use `EXIT SUB` to return early. |
| `CALL MENU.GREET("NOVA")` | Call a routine in an imported file. Use `CALL GREET("NOVA")` to call a routine in the current file. |
| `FUNCTION DOUBLE(X) = X * 2` | Declare a function on one numbered line and use it in an expression such as `PRINT DOUBLE(8)`. `DEF FNDOUBLE(X) = X * 2` is the classic spelling and is called as `FNDOUBLE(8)`. |
| `CHAIN "LEVEL2.BAS"[, line]` | From the main program, load another program from `C:` and run it from its first line or the specified line. Relative paths use the current entry program’s folder. The next program starts with fresh variables, tasks, timing, and graphics. |

Each call gets its own local variables. Numeric and string parameters are copied in, and argument types must match. The caller resumes after `CALL`. Line numbers are local to each file, and jumps stay inside their current routine or the main program. Statements outside `SUB` blocks in imported files are available as source for declarations and `DATA`. Execution starts in the entry program. `CALL` and `TASK START` can enter imported routines.

Functions can read their parameters and variables declared with `SHARED`. A function name ending in `$` returns a string. An imported function is called as `ALIAS.NAME(arguments)`. Declare functions outside `SUB` blocks.

Save the following as `MENU.BAS`.

```basic
10 SUB GREET(NAME$)
20 PRINT "WELCOME, "; NAME$
30 END SUB
40 FUNCTION LABEL$(N) = "LEVEL" + STR$(N)
```

Use `NEW` and save this program as `MAIN.BAS` in the same folder. It prints the greeting and writes the starting level to a file.

```basic
10 IMPORT "MENU.BAS" AS MENU
20 CALL MENU.GREET("NOVA")
30 OPEN "LEVEL.TXT" FOR OUTPUT AS #1
40 PRINT #1, MENU.LABEL$(2)
50 CLOSE #1
60 CHAIN "LEVEL2.BAS"
```

Use `NEW` again and save this as `LEVEL2.BAS`. Enter `RUN "MAIN.BAS"` to see `WELCOME, NOVA` followed by `ENTERING LEVEL 2`. Each program opens the data file with its own file handle.

```basic
10 OPEN "LEVEL.TXT" FOR INPUT AS #1
20 LINE INPUT #1, TITLE$
30 CLOSE #1
40 PRINT "ENTERING "; TITLE$
50 END
```

## Shareable project disks

A project bundle holds up to **16 files and 128 KiB total**, including its index. Put `MAIN.BAS` at the top of your project directory. Put helper `.BAS` files, text maps, and `.SBT` textures beside it or in subdirectories. `PACK` includes every file in that directory tree, so keep personal save files in a separate folder when sharing a project.

| DOS command | Behavior |
| --- | --- |
| `PACK GAME MYGAME` | In practice, save the `GAME` folder as `MYGAME.SBP` in your local program library. Use a fresh label for each new copy. |
| `PACK GAME A:` | Put the project onto the program disk in drive `A:`. This replaces the contents of that disk. |
| `DIR A:` | Inspect the files on an inserted project disk. |
| `INSTALL A: C:\MYGAME` | Copy the project into a new virtual folder. Use `B:` if the disk is in the other bay. An existing folder is kept intact. |
| `RUN C:\MYGAME\MAIN` | Run the installed entry program. Its relative map, texture, and module paths work inside the new folder. |

To take a project from practice into a round, select its `.SBP` entry in the shop’s **Program disk** item. The disk can be handed to another player. They can insert it, install the project, and run `MAIN`. In local practice, `INSTALL MYGAME C:\MYGAME` can also install directly from your library. Single-program `.BAS` floppies still use `RUN A:` or `LOAD "A:"`.

## Values, variables, and expressions

- Numbers use double-precision floating point. Examples of literals include `42`, `3.5`, `1E-3`, and `&HFF` for hexadecimal.
- Strings use double quotes, for example `"HELLO"`. `+` joins two strings. Use `CHR$(34)` to include a quote character in a string and `STR$` or `VAL` to convert between numbers and strings.
- A variable name starts with a letter and can include letters, digits, and underscores. Use up to 15 characters before an optional `$`. A name ending in `$` holds a string. New numeric variables start at `0` and new string variables at `""`.
- `LET SCORE = 10` and `SCORE = 10` are equivalent. Assignments and comparisons require matching types. `SWAP A, B` exchanges two same-type variables or array elements.
- `DIM A(10), NAME$(4), GRID(2, 3)` creates arrays with inclusive upper bounds. `A` has indexes `0` through `10` and `GRID` has 12 elements. Subscripts and bounds are rounded down. Declare arrays before use, especially two-dimensional arrays. An undeclared array gets a first upper bound of `10` and a second upper bound of `10` if its first reference uses a nonzero second index, or `0` otherwise. A scalar and an array may share a name.

| Precedence, highest first | Operators |
| --- | --- |
| Grouping | `(expression)` |
| Exponentiation | `^`, evaluated left to right. Write `2 ^ (-3)` for a negative exponent. |
| Unary sign | `+`, `-` |
| Multiplication and division | `*`, `/`, `\`, `MOD` |
| Addition and subtraction | `+`, `-` |
| Comparisons | `=`, `<>`, `<`, `>`, `<=`, `>=` |
| Bitwise complement | `NOT` |
| Bitwise AND | `AND` |
| Bitwise OR | `OR` |

`/` divides using floating point. `\` floors both operands, divides, and truncates the result toward zero. `MOD` gives the remainder after flooring both operands. Comparisons return `-1` for true and `0` for false. String comparisons are case-sensitive. `NOT`, `AND`, and `OR` convert numeric operands to integers by truncating toward zero and operate on their bits. `AND` and `OR` evaluate both sides.

## Control flow and program data

| Statement | Behavior |
| --- | --- |
| `IF condition THEN action [ELSE action]` | Each branch may start with a statement or a literal line number. A nonzero number or nonempty string is true. Everything after `THEN` on that line belongs to the true branch until `ELSE`, and everything after `ELSE` belongs to the false branch. With no `ELSE`, a false condition advances to the next line. `IF condition GOTO 100` is also accepted. Keep nested decisions on separate lines. |
| `GOTO 100` | Jump to an existing line. |
| `GOSUB 100` / `RETURN` | Call a subroutine and resume after the call when it returns. |
| `ON expression GOTO 100, 200, 300` / `ON expression GOSUB 100, 200, 300` | Round the selector down and use it as a one-based index. A selector outside the list falls through. |
| `FOR I = start TO limit [STEP increment]` / `NEXT [I]` | Repeat with a numeric counter and inclusive limit. The limit and step are evaluated at entry. The default step is `1`. Use `STEP -1` to count down. `NEXT J, I` can close nested loops from inner to outer. |
| `WHILE condition` / `WEND` | Test before each iteration and repeat while the condition is true. |
| `DATA item, item` / `READ target, target` | Store literal items and read them in source order. Quote strings that contain commas or colons. Numeric destinations parse the item as a number. Put each `DATA` statement on its own numbered line so every list is available to `READ`. |
| `RESTORE [line]` | Reset reading to the start of the program or to an existing line. The next `READ` finds data at or after that line. |
| `END`, `STOP` | Finish the current program. Reaching the end of the last line also finishes it. From BASIC this returns to `Ok`. A program launched from DOS returns to DOS. |
| `SYSTEM` | Leave BASIC and return to DOS. |

```basic
10 DIM ITEM$(2)
20 FOR I = 0 TO 2
30 READ ITEM$(I)
40 NEXT I
50 FOR I = 2 TO 0 STEP -1
60 GOSUB 100
70 NEXT I
80 END
100 PRINT ITEM$(I)
110 RETURN
200 DATA "APPLE", "PEAR", "PLUM"
```

This prints `PLUM`, `PEAR`, and `APPLE` on successive lines.

## Terminal input and output

| Statement or function | Behavior |
| --- | --- |
| `PRINT` or `?` | Print expressions or, with no arguments, a blank line. `;` joins adjacent items. `,` advances to the next 14-column print zone. A trailing `;` or `,` suppresses the final newline. Numbers include a trailing space and, if nonnegative, a leading space. |
| `PRINT TAB(n); value` | Move to one-based column `n` before printing. A target before the cursor starts a new line. A target past the right edge uses the last column. |
| `PRINT SPC(n); value` | Write `n` spaces before printing. `TAB` and `SPC` are print controls. |
| `INPUT ["Prompt";] target[, target...]` | Wait for Enter and assign comma-separated fields to variables or array elements. The prompt may be followed by `,` to suppress the automatic `? `. Quote a typed field to preserve commas inside it. An invalid numeric field asks for the input again. |
| `LINE INPUT ["Prompt";] text$` | Read the whole typed line into one string, including commas and leading spaces, within the input limit. |
| `INKEY$` | Poll the oldest queued key. The result is `""` when the queue is empty. Enter and Backspace arrive as `CHR$(13)` and `CHR$(8)`. Arrow keys return two bytes beginning with `CHR$(255)`, followed by `H` for up, `P` for down, `K` for left, or `M` for right. |
| `CLS` | Clear the text screen and move the cursor to row 1, column 1. |
| `LOCATE row[, column]`, `LOCATE , column` | Move the cursor using one-based coordinates. An omitted coordinate keeps its current value. |
| `COLOR foreground[, background]` | Change the color of future text. See the palette below. An optional background argument is accepted and ignored. |
| `SCREEN(row[, column])` | Return the character code at a one-based cell. The column defaults to `1`. Empty or out-of-range cells return `32`, the code for a space. |
| `SLEEP [seconds]` | Pause execution for the given duration. It defaults to one second and clamps values to the range 0–60 seconds. Fractional seconds are supported. |
| `BEEP` | Play the terminal beep. |

| `COLOR` value | Foreground |
| --- | --- |
| `4`, `5`, `12`, `13` | Red |
| `1`, `3`, `9`, `11` | Blue |
| `2`, `6`, `10`, `14` | Yellow |
| All other values | White |

## Frame timing and game input

| Syntax | Behavior |
| --- | --- |
| `FRAME RATE 30` | Start a frame clock at `15`, `20`, `30`, or `60` updates a second. `FRAME RATE 0` turns it off. A fresh `RUN` starts with the clock off. |
| `FRAME WAIT` | Yield until the next scheduled update, skipping deadlines that have already passed. |
| `FRAMEFPS`, `FRAMEDT` | Read the configured rate and the elapsed seconds between frame updates. `FRAMEDT` starts at zero. |
| `KEYDOWN("LEFT")` | Return `-1` while a key is held and `0` otherwise. |
| `KEYPRESSED("SPACE")` | Return `-1` once for a press since the last check for this key. Multiple presses between checks can coalesce. |
| `MOUSE ON`, `MOUSE OFF` | Enable or disable the terminal’s mouse for the running program. Programs can draw their own pointer. |
| `MOUSEX`, `MOUSEY`, `MOUSEB` | Read the pointer on the 320×200 screen and a button mask. Left is `1`, right is `2`, and middle is `4`. Coordinates are `-1` and buttons are `0` while the mouse is unavailable. |

Both key functions accept letters, digits, `UP`, `DOWN`, `LEFT`, `RIGHT`, `SPACE`, `ENTER`, `BACKSPACE`, `SHIFT`, and `CTRL`. `INKEY$` continues to read the separate queue of typed keys.

This program draws a pointer while the terminal has mouse input. Hold the left button to change its color. Press **Q** to finish.

```basic
10 SCREEN 13
20 MOUSE ON
30 FRAME RATE 30
40 CLS
50 X = MOUSEX: Y = MOUSEY: C = 15
60 IF MOUSEB AND 1 THEN C = 12
70 IF X >= 0 THEN LINE X - 3, Y, X + 3, Y, C: LINE X, Y - 3, X, Y + 3, C
80 FLIP
90 FRAME WAIT
100 IF KEYDOWN("Q") THEN END
110 GOTO 40
```

## Background tasks

A running program can have one main task and up to three background tasks. Each task gets its own call stack, local variables, file handles, and timing. Tasks take turns executing and share the terminal’s statement budget. `FRAME RATE`, `FRAME WAIT`, `SLEEP`, and `SOUND WAIT` apply to the task that uses them.

| Syntax | Behavior |
| --- | --- |
| `TASK START MUSIC() AS ID` | Start a named `SUB` in the background. `AS ID` is optional and stores its numeric task ID. Use `TASK START AUDIO.MUSIC()` for an imported routine. |
| `TASK YIELD` | Give other tasks a turn and resume on the next host tick. |
| `TASK STOP ID` | Stop a background task and discard its unfinished file writes. A task can stop itself with `TASK STOP TASKID`. |
| `TASKID`, `TASKACTIVE(ID)` | Read the current task ID, or test whether another task is active. The main task has ID `1`. |
| `SHARED SCORE, MESSAGE$` | Declare numeric or string scalars shared by the whole program. Declare them in the main program before using them. A routine parameter with the same name is local to that call. |

The main task handles console `INPUT`, `SCREEN`, and `FLIP`. While it waits at `INPUT`, background tasks can keep running. The tasks share the terminal screen and sound queues. A background task finishes when its starting `SUB` returns or when it executes `STOP` or `END`. Ending the main program, pressing **Ctrl+C**, or hitting a runtime error stops all tasks.

This listing runs the main loop at 30 Hz and a separate counter at 15 Hz.

```basic
10 SHARED BEATS
20 TASK START COUNTER() AS T
30 FRAME RATE 30
40 FRAME WAIT
50 A = A + 1
60 IF A < 5 THEN 40
70 PRINT "BACKGROUND TICKS:"; BEATS; "MAIN TICKS:"; A
80 TASK STOP T
90 END
100 SUB COUNTER()
110 FRAME RATE 15
120 FRAME WAIT
130 BEATS = BEATS + 1
140 GOTO 120
150 END SUB
```

## 2D graphics and textures

`SCREEN 13` opens a 320×200 screen with 16 indexed colors. Pixel coordinates start at `(0, 0)` in the top-left. Drawing changes the back buffer. `FLIP` presents that buffer, and `SCREEN 0` returns to text mode. A numbered program returns to text when it finishes. Use `FRAME WAIT`, `SLEEP`, or an input loop when you want to keep a frame visible.

| Syntax | Behavior |
| --- | --- |
| `PSET x, y[, color]`, `POINT(x, y)` | Set a pixel or read its color from the back buffer. `POINT` returns `-1` outside the screen. |
| `LINE x0, y0, x1, y1[, color]` | Draw a line between two points. |
| `BOX x0, y0, x1, y1[, color]`, `FILLRECT x0, y0, x1, y1[, color]` | Draw a rectangular outline or fill a rectangle. |
| `CIRCLE x, y, radius[, color]`, `PAINT x, y[, color]` | Draw a circle or flood-fill connected pixels of the color at `(x, y)`. |
| `COLOR index`, `PALETTE index, red, green, blue` | Select the default drawing color or change one palette entry. Indices use `0`–`15` and RGB components use `0`–`255`. |
| `CLS`, `FLIP` | Clear the back buffer to color 0, or present its current pixels and palette. |
| `TEXTURE NEW id, width, height` | Make a blank texture. IDs use `1`–`16`. Width and height can each be `1`–`128`. |
| `TEXPSET id, x, y, color`, `TEXPOINT(id, x, y)` | Set or read a pixel in a texture. |
| `TEXTURE CAPTURE id, x, y, width, height` | Copy an area from the back buffer into a texture. |
| `TEXTURE LOAD id, "ART.SBT"`, `TEXTURE SAVE id, "ART.SBT"` | Load or save texture data on the virtual `C:` drive. |
| `SPRITE id, x, y[, transparent]` | Draw a texture. If supplied, pixels matching the transparent color are skipped. |
| `TEXSTRIP id, sourceX, x, y, height[, transparent]` | Draw one texture column scaled to the requested height. |

To use your own PNG, enter `IMPORT PNG "C:\Art\wall.png" AS "WALL.SBT"` at `Ok`. The client converts the local image to the default palette and uploads the texture to the terminal’s virtual disk. PNGs can be up to 128×128 and 256 KiB. Transparent pixels map to color 0. Draw with `SPRITE id, x, y, 0` to preserve the cutout. An `.SBT` file is plain text with an `SBT1 width height` header followed by one row of hexadecimal palette indices per image row.

This program creates and displays a checkerboard texture for three seconds.

```basic
10 SCREEN 13
20 TEXTURE NEW 1, 8, 8
30 FOR Y = 0 TO 7
40 FOR X = 0 TO 7
50 TEXPSET 1, X, Y, 9 + ((X + Y) MOD 2)
60 NEXT X
70 NEXT Y
80 SPRITE 1, 16, 16
90 FLIP
100 SLEEP 3
110 END
```

## 3D graphics

`SCREEN 3` opens a 320×200 3D view on the terminal. Coordinates use X and Z across the floor and Y for height. Objects stay in the scene until removed, and the renderer uses depth so nearer surfaces can cover farther ones. `FLIP` presents the current scene and 2D overlay together. In 3D mode, drawing color `0` in the overlay is transparent. `CLS` clears the overlay, and `CLEAR3D` removes the scene’s objects. `SCREEN 0` returns to text mode.

| Syntax | Behavior |
| --- | --- |
| `CAMERA3D x, y, z, targetX, targetY, targetZ[, fov]` | Set where the camera is and what it looks at. The field of view can range from `20` to `120` degrees and defaults to `65`. |
| `BACK3D color` | Set the scene background from the graphics palette. |
| `BOX3D id, x, y, z, width, height, depth[, color]` | Create or replace a box at the given center. Dimensions must be positive. |
| `TRI3D id, ax, ay, az, bx, by, bz, cx, cy, cz[, color]` | Create or replace a flat-colored triangle. Its vertices are relative to its origin, which starts at `(0, 0, 0)`. |
| `MOVE3D id, x, y, z`, `TURN3D id, degrees` | Set the object’s position or rotation about its vertical axis. |
| `HIDE3D id[, hidden]`, `DEL3D id` | Hide an object, show it again with `HIDE3D id, 0`, or remove it. |
| `MATERIAL3D slot, texture` | Copy an existing texture into one of three 3D material slots. Several objects can share a slot. Use texture ID `0` to empty the slot. |
| `TEX3D id, slot` | Apply a material to a box or triangle. Use slot `0` to return to the object's solid color. An empty slot also uses the solid color. |
| `UV3D id, u1, v1, u2, v2, u3, v3` | Choose which part of the texture maps to each triangle vertex. The default is `(0,0), (1,0), (0,1)`. |

Object IDs range from `1` to `64`. Shapes can use all 16 palette colors. A BASIC program can implement movement and collision using level data. `MAZE3D` shows a first-person camera, tile collision, a door, and an overlay crosshair. Use `RUN "MAZE3D"` at `Ok`. The arrow keys move and turn, **E** opens the door, and **Q** quits.

### Textured surfaces

Use a texture created with `TEXTURE NEW` and `TEXPSET`, captured with `TEXTURE CAPTURE`, or loaded with `TEXTURE LOAD`. To use a PNG, import it as an `.SBT` first. `MATERIAL3D` copies the pixels when called. Call it again after editing the source texture, and use `FLIP` to show the result. Material pixels use the current graphics palette, including opaque color `0`.

Boxes stretch the full image across each face. For floors and walls made from two triangles, use `UV3D` to give their shared corners matching coordinates. `(0,0)` is the upper-left of the image and `(1,1)` is the opposite corner. Coordinates can range from `-16` to `16` and repeat every whole unit, so an edge from `0` to `4` repeats the texture four times. Fractional coordinates select part of an image, which lets one texture contain several tiles.

This program draws a checker texture in BASIC and applies it to a box for five seconds.

```basic
10 SCREEN 3
20 TEXTURE NEW 1, 4, 4
30 FOR Y = 0 TO 3
40 FOR X = 0 TO 3
50 TEXPSET 1, X, Y, 9 + ((X + Y) MOD 2) * 5
60 NEXT X
70 NEXT Y
80 MATERIAL3D 1, 1
90 BOX3D 1, 0, 1, 0, 2, 2, 2
100 TEX3D 1, 1
110 TURN3D 1, 25
120 FLIP
130 SLEEP 5
140 END
```

## Programmable sound

Staragol BASIC has two square-wave voices. Notes on one voice play in order, and both voices can play at once. A program can keep updating its screen and reading input while notes play. `BEEP` plays the terminal’s original fixed beep.

| Syntax | Behavior |
| --- | --- |
| `SOUND frequency, milliseconds[, voice[, volume]]` | Queue a note. Frequencies are `20`–`6000` Hz and durations are `20`–`5000` ms. Frequency `0` queues a rest. The voice defaults to `1`. Volume is `0`–`15` and defaults to `15`. |
| `SOUND WAIT [voice]` | Pause the program until the selected voice finishes. Omit the voice to wait for both. |
| `SOUND OFF [voice]` | Clear and silence the selected voice. Omit the voice to clear both. |
| `SOUNDCOUNT(voice)`, `SOUNDCOUNT()` | Count current and queued notes, including rests, for one voice or both. Each voice holds up to 32 notes. |
| `SOUNDMS(voice)`, `SOUNDMS()` | Return the remaining milliseconds for one voice or the longer of the two queues. |

A numbered program clears its queues on `END`, `STOP`, a break, or a runtime error. Put `SOUND WAIT` before `END` to let a tune finish. In a game loop, check `SOUNDCOUNT(voice)` before adding notes to a nearly full queue. The sound comes from the in-world terminal, and nearby multiplayer clients synthesize it locally.

```basic
10 SOUND 523, 120, 1, 11
20 SOUND 262, 240, 2, 7
30 SOUND 659, 120, 1, 11
40 SOUND 0, 80, 1
50 SOUND 784, 240, 1, 11
60 SOUND 392, 320, 2, 7
70 SOUND WAIT
80 END
```

## Built-in functions

`[ ]` in the syntax tables marks an optional argument. Omit the brackets when typing BASIC. Unless specified otherwise, built-in arguments that require a whole number are rounded down.

### Math and time

| Function | Result |
| --- | --- |
| `ABS(x)`, `SGN(x)` | Absolute value, or the sign as `-1`, `0`, or `1`. |
| `INT(x)`, `FIX(x)`, `CINT(x)` | Floor, truncate toward zero, or round by computing `INT(x + 0.5)`. For example, `CINT(-1.5)` gives `-1`. |
| `SQR(x)` | Square root of a nonnegative number. |
| `SIN(x)`, `COS(x)`, `TAN(x)`, `ATN(x)` | Trigonometric functions and arctangent. Angles are in radians. |
| `LOG(x)`, `EXP(x)` | Natural logarithm of a positive number, or the exponential with the input capped at `700`. |
| `RND`, `RND(x)` | Next pseudorandom number in `[0, 1)`. The argument is evaluated but its value is ignored. Use `RANDOMIZE [seed]` to reseed. With no seed, it uses the host clock. |
| `PI` | The constant π. |
| `TIMER` | Seconds from the host’s elapsed-time clock, modulo `86400`. |

### Strings

| Function | Result |
| --- | --- |
| `LEN(s$)` | Length in bytes. |
| `VAL(s$)` | Number parsed from the start of the string. Returns `0` when there is no numeric prefix. |
| `STR$(x)` | Formatted numeric text with a leading space for nonnegative values. |
| `ASC(s$)`, `CHR$(n)` | First byte’s code (`0` for the empty string), or a string from a byte code. Use codes `1`–`255` for a nonempty result. |
| `LEFT$(s$, count)`, `RIGHT$(s$, count)` | First or last `count` bytes. A count greater than the string length returns the whole string. The count defaults to `0` if omitted. |
| `MID$(s$[, start[, count]])` | Substring from a one-based position, to the end if count is omitted. Start defaults to `1`. A start past the end returns `""`. |
| `INSTR(s$, find$)`, `INSTR(start, s$, find$)` | One-based position of the first case-sensitive match, or `0` if absent. Default start is `1`. |
| `UCASE$(s$)`, `LCASE$(s$)` | Uppercase or lowercase text. Use ASCII letters for predictable case conversion. |
| `SPACE$(count)`, `STRING$(count[, value])` | Repeat a space, a numeric byte code, or the first byte of a string. Counts range from `0` to `255`. `STRING$` defaults to spaces when the value is omitted. |

## Current limits and compatibility

| Area | Current limit |
| --- | --- |
| Stored source | 4,000 lines numbered `1`–`65529`. Each source line can contain up to 1,024 bytes, including its line number. |
| Prompt editing | One undo snapshot. The input field keeps eight recent entries for recall with **Up** and **Down**. |
| Program files | 48 KiB per BASIC program, including line numbers and line endings. `FILES` displays up to 48 names. The game uses a shared table of 64 program-disk slots. |
| Linked source | One entry file and up to eight distinct imports, with 128 KiB total source. Each file can declare up to 32 routines total, counting both `SUB` and function declarations. Each routine can take up to eight parameters. |
| Functions | One expression per function. Up to 16 nested calls and up to 1,500 function calls per terminal tick across all tasks. |
| Project bundles | 16 files and 128 KiB total, including the bundle index. Multiplayer transfers use chunks of up to 12 KiB. |
| Virtual `C:` disk | 512 KiB total, up to 128 files and directories, and 64 KiB per data file. Eight open file handles per task. `LINE INPUT #` accepts up to 255 bytes per line. |
| Persistent `S:` drive | Eight text files and 32 KiB total per player and save ID. Each file can hold up to 16 KiB. |
| Values | 200 variable entries per BASIC session, with scalars and arrays counted separately. Strings hold up to 255 bytes. The screen displays printable ASCII and renders most other bytes as `?`. |
| Arrays | Up to two dimensions and 20,000 elements per array, counting index `0` in each dimension. Repeating `DIM` for an allocated array raises `?DUPLICATE DEFINITION`. `RUN` or `NEW` clears allocations. |
| Control flow | Each task has 64 stack entries shared by `CALL`, `GOSUB`, `FOR`, and `WHILE`. Up to four tasks share 1,500 statement steps per terminal tick. A `FOR` loop with `STEP 0` can keep running until interrupted. |
| Screen and keyboard | Text mode uses 21 rows × 60 columns and four foreground colors. Graphics modes use 320×200 and 16 palette entries. Programs can hold up to 16 textures and 64 3D objects. `INKEY$` consumes one key from a 16-key queue. **Ctrl+C** interrupts execution and input waits. |
| Mouse | Positions use X from 0 to 319 and Y from 0 to 199. `MOUSEB` reports the current state of three buttons. |
| 3D materials | Three material slots per scene. Each can hold an opaque palette-indexed texture up to 128×128. Boxes use one material across all faces. Triangles support custom UV coordinates. |
| Sound | Two voices with up to 32 notes per voice. Each note is 20–5,000 ms. Nearby listeners receive bounded note updates. |

Staragol BASIC supports the statements and functions listed in this reference. The compatibility statements `KEY`, `WIDTH`, `DEFINT`, `DEFSNG`, `DEFDBL`, `DEFSTR`, and `CLEAR` are accepted and skipped. `SCREEN` supports modes `0`, `3`, and `13` and skips other legacy modes. `SCREEN(row, column)` still reads the text grid. `RUN` or `NEW` resets variables. Block `IF` is unsupported. Program-level file I/O supports text on virtual `C:` and the persistent `S:` drive. Use `LOAD` and `SAVE` at `Ok` for BASIC listings, including the listing on a program floppy.

Use one decision per source line when combining branches. `ELSE` matching scans the rest of the line for the first candidate outside quotes. `READ` advances to the next line after finishing a `DATA` list, so write additional lists on new lines. A normal `RUN` starts fresh. `CONT` is unavailable after `STOP`, a break, or an error.

## Reading errors

Errors in a numbered program usually show the line number, for example `?TYPE MISMATCH IN 40`. Use `EDIT` at `Ok` to recall it. Common errors include `?UNDEFINED LINE NUMBER` for a missing jump target, `?SUBSCRIPT OUT OF RANGE` for an invalid index, `?OUT OF DATA` when `READ` runs out of items, and `?DIVISION BY ZERO` when a divisor is zero.

| Syntax | Behavior |
| --- | --- |
| `ON ERROR GOTO 900` | Send a runtime error in the main program to line 900. `ON ERROR GOTO 0` disables the trap. |
| `ERR`, `ERL`, `ERR$` | Read the error code, source line that called the failing operation, and message. For example, division by zero is `11` and file not found is `53`. |
| `RESUME`, `RESUME NEXT`, `RESUME 100` | Retry the failed statement, go to the next numbered line, or resume at an explicit line. |
| `ERROR 42` | Raise an error with a program-supplied code from 1 to 255. |

The trap handles synchronous errors in the main task’s entry program, including errors raised while evaluating a function expression. Link errors, errors in a `SUB` or background task, and another error while the handler is active still stop the program. Any effects of a statement before it failed remain in place. Put operations on separate numbered lines if you want `RESUME NEXT` to skip a failed operation and run the next one.

```basic
10 ON ERROR GOTO 100
20 PRINT 12 / 0
30 PRINT "CONTINUING"
40 END
100 PRINT ERR; ERL; ERR$
110 RESUME NEXT
```

The implementation is in `src/basic.c`, with terminal integration in `src/terminal.c` and screen and key definitions in `src/game.h` in the Commissioners source tree.
