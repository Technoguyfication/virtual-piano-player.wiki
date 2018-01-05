Music files are normal text documents (*.txt), that contain a set of keys and timings for the application to press. This is very similar to AutoHotkey, but simpler and more optimized for playing music pieces.

## File format:
Files are to be encoded in ASCII encoding. Any unicode characters will be ignored. Files are read from the top of the file to the bottom, playing the piece as it reads along. There are three types of lines, which will be explained later on this page. You may only have one line type per line, for example you cannot have a comment and music data on the same line. Line breaks do not cause any pause in the music. You may have as many line breaks as you want without changing the timing of the piece.

### Music Data
Notes are inputted literally as the keyboard keys required to play them. Use spaces or periods (`.`) to wait for a one note per character. Use brackets (`[ ]`) to play notes at the same time.

For example, `isoO isoO` would play the keys `i`, `s`, `o`, and `(shift) + o` in a sequence, wait for one note, and play the previous keys again.

Example: `[sg] [sg] d [sg] sgds [sg] d jkjhk`

### Comments
A comment line is any line beginning with a pound sign / octothorpe (`#`). The rest of the line will be ignored by the program. This can be used to explain areas of the music, or to disable a part of the piece without deleting the data.

Example: `# This is a comment! Anything written here will be ignored by the program.`

### Directives
A *directive* is a command to the program that is not played, but changes the way the following notes are played. For example, you could change the BPM of a section of the music.

Start a directive line by entering a `,` at the beginning of the line, and the name of the directive following it. For directives that accept arguments, they may be spaced with a single space character after the name. Example: `,bpm 60`

| Directive    | Explanation    | Usage    |
|--------------|----------------|----------|
|bpm           |Changes the BPM of the following notes. See [this page](http://bradthemad.org/guitar/tempo_explanation.php) for a list of common BPMs and their respective *n*th notes. |`,bpm (BPM)` |
|wait          |Waits for a specified amount of time. Typing a number by itself will wait for *n* amount of beats, and typing a number suffixed by `ms` will wait for the specified amount of milliseconds.|`,wait (note count)` or `,wait (milliseconds)ms` |
|stop          |Stops the program from processing the rest of the file, ignoring anything after this line. Files are terminated automatically at the end, so there is no need to use this.|`,stop`|
|tag           |Sets a marker in the file to be referenced by the `goto` directive. The tag name may be alphanumeric, but may not contain symbols or spaces.|`,tag (tag name)` |
|goto          |Plays from the specified tag a certain amount of times. |`,goto (tag name) (amount of times)` |
|set           |Sets a variable. See below for information on how to use variables. |`,set (variable name) (variable text)` |

### Variables
Variables are not lines, but instead can be employed to reuse pieces of information in the music file. Variables can be defined using the `set` directive, and can be inserted anywhere into the code by typing the name of the variable between two braces i.e. `{variable}` Variables are always interpreted literally as the text data they contain. "Expanding" a variable is very similar to a programming [macro](https://en.wikipedia.org/wiki/Macro_(computer_science)).

For example, you could define a BPM at the beginning of the file, and reuse it again to avoid typing it multiple times. This comes with the added advantage of being able to change a single value and modify the BPM for multiple sections of the piece.

Example:
```
,set mainbpm 60
,bpm {mainbpm}
# notes here
```

You can also use variables in the music data, for example if you need to reuse a section of notes multiple times, you can put them in a variable and use them inside the piece.

Example:
```
,set chorus isoO isoO isoOPOoO
{chorus}
{chorus}
```

## A full music file

```
# Triage at Dawn, Half Life 2

# Quarter notes
,bpm 60

# Using spaces to denote pauses in the music
,tag start
s p s a o p u y t u y u

# Using a 1 with goto plays the section twice, because it was already played once before the directive
,goto start 1

,tag middle
fpufpufp
,goto middle 1

,tag middle2

# This line of music is defined inside a variable to demonstrate how they work
,set mid2 dpudpudp
{mid2}

,goto middle2 1

# Extra pauses are denoted with periods, to show the length
l j l k h k j . z

# This directive is normally unnecessary, but it's demonstrated here
,stop

# Anything beneath the stop directive is not parsed
```
