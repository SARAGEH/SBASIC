# Staragol BASIC language reference

This reference covers the Staragol BASIC 2.1 interpreter in Commissioners. See the [quick start](README.md#your-first-program) to enter and run your first program.

## Program lines and the `Ok` prompt

Programs are plain text. Each stored line starts with a number from `1` to `65529`. Lines run in ascending numeric order unless a statement changes control flow. Numbering by tens leaves room to insert lines. Use `:` between statements on the same line, and `REM` or `'` for a comment through the end of the line. Keywords and variable names are case-insensitive. String contents preserve case. Use spaces for indentation and token separation.

Unnumbered statements such as `PRINT 2 + 3` run immediately. Use numbered lines for programs that span multiple lines. At the `Ok` prompt, the interpreter also recognizes these commands.

| Command | Behavior |
| --- | --- |
| `RUN`, `RUN 100`, `RUN "GUESS"` | Run from the first line, start at an existing line number, or load and run a named program. Each run resets variables, the `DATA` position, pending keys, delays, and the foreground color. |
| `LIST`, `LIST 100`, `LIST 100-200` | Show all lines, a single line, or an inclusive range. `LIST -200` and `LIST 100-` leave one end open. |
| `DELETE 100`, `DELETE 100-200` | Remove a line or an inclusive range from the program in memory. `DELETE 100-` removes line 100 onward. |
| `NEW` | Clear the current program, variables, and remembered filename. |
| `LOAD "NAME"` | Replace the program in memory with the named file. Use `LOAD "A:"` or `LOAD "B:"` for the program in that floppy bay. |
| `SAVE "NAME"`, `SAVE` | Save the current program under a name, or reuse the remembered name. The program must contain at least one line. `SAVE "A:"` and `SAVE "B:"` overwrite the contents of the inserted program disk under its existing label. |
| `FILES`, `DIR` | List built-in, terminal-local, and available library programs. Use DOS `DIR A:` or `DIR B:` to inspect a floppy bay. |
| `SYSTEM`, `EXIT`, `QUIT` | Leave BASIC and return to Staragol DOS. In stored programs, use `SYSTEM`. |
| `CONT` | Reports `?CAN'T CONTINUE`. Start another run with `RUN`. |

Use names of one to eight letters, digits, or underscores for portable `.BAS` filenames. The prompt normalizes names to uppercase and accepts an optional `.BAS` extension. A named load checks the terminal’s saved files, the built-in programs, and then the local practice library when available. A named save writes to the terminal and also goes to the player’s library in practice mode. On the host, the bundled programs live in `resources/basic/` and the local practice library in `programs/` under the game’s working directory.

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
| Stored source | 1,000 lines numbered `1`–`65529`. Loaded text is read up to 299 bytes per line, including the line number. The in-game input field accepts up to 119 bytes per submission. |
| Program files | 16 KiB per saved program. Each terminal has 16 local save slots in addition to its built-ins. Library filenames support up to eight letters, digits, or underscores. The program listing displays up to 48 names. The game uses a shared table of 64 program-disk slots. |
| Values | 200 variable entries per BASIC session, with scalars and arrays counted separately. Strings hold up to 255 bytes. The screen displays printable ASCII and renders most other bytes as `?`. |
| Arrays | Up to two dimensions and 20,000 elements per array, counting index `0` in each dimension. Repeating `DIM` for an allocated array raises `?DUPLICATE DEFINITION`. `RUN` or `NEW` clears allocations. |
| Control flow | `GOSUB`, `FOR`, and `WHILE` share 64 stack entries. The interpreter executes up to 1,500 statement steps per tick. A `FOR` loop with `STEP 0` can keep running until interrupted. |
| Screen and keyboard | 21 rows × 60 columns, four foreground colors, and a 16-key queue. `INKEY$` consumes one queued key per call. **Ctrl+C** interrupts execution and input waits. |

Staragol BASIC supports the statements and functions listed in this reference. The compatibility statements `KEY`, `WIDTH`, `SCREEN`, `DEFINT`, `DEFSNG`, `DEFDBL`, `DEFSTR`, and `CLEAR` are accepted and skipped. Use `SCREEN(row, column)` in an expression to read the text grid, and use `RUN` or `NEW` to reset variables. Graphics modes, block `IF`, and program-level file I/O such as `OPEN` are unsupported. `.BAS` program files are managed through the prompt’s `LOAD` and `SAVE` commands. Programs run inside the terminal and have no API for opening arbitrary host files or network connections.

Use one decision per source line when combining branches. `ELSE` matching scans the rest of the line for the first candidate outside quotes. `READ` advances to the next line after finishing a `DATA` list, so write additional lists on new lines. A normal `RUN` starts fresh. `CONT` is unavailable after `STOP`, a break, or an error.

## Reading errors

Errors in a numbered program usually show the line number, for example `?TYPE MISMATCH IN 40`. Use `LIST 40` at `Ok` to inspect it. Common errors include `?UNDEFINED LINE NUMBER` for a missing jump target, `?SUBSCRIPT OUT OF RANGE` for an invalid index, `?OUT OF DATA` when `READ` runs out of items, and `?DIVISION BY ZERO` when a divisor is zero. Fix the line by re-entering it and then run again.

The implementation is in `src/basic.c`, with terminal integration in `src/terminal.c` and screen and key definitions in `src/game.h` in the Commissioners source tree.
