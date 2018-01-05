Music files are normal text documents (*.txt), that contain a set of keys and timings for the application to press. This is very similar to AutoHotkey, but simpler and more optimized for playing music pieces.

## File format:
Files are to be encoded in ASCII encoding. Any unicode characters will be ignored. Files are read from the top of the file to the bottom, playing the piece as it reads along. There are three types of lines, which will be explained later on this page. You may only have one line type per line, for example you cannot have a comment and music data on the same line.

### Directives
A *directive* is a command to the program that is not played, but changes the way the following notes are played. For example, you could change the BPM of a section of the music.

Start a directive line by entering a `@` at the beginning of the line, and the name of the directive following it. For directives that accept arguments, they may be spaced with a single space character after the name. Example: `@bpm 60`

| Directive    | Explanation    | Usage    |
|--------------|----------------|----------|
|bpm           |Changes the BPM of the following notes. See [this page](http://bradthemad.org/guitar/tempo_explanation.php) for a list of common BPMs and their respective *n*th notes. |`@bpm (BPM)` |
|wait          |Waits for a specified amount of time. Typing a number by itself will wait for *n* amount of beats, and typing a number suffixed by `ms` will wait for the specified amount of milliseconds.|`@wait (note count)` or `@wait (milliseconds)ms` |
|stop          |Stops the program from processing the rest of the file, ignoring anything after this line. Files are terminated automatically at the end, so there is no need to use this.|`@stop`|
|tag           |Sets a marker in the file to be referenced by the `goto` directive. The tag name may be alphanumeric, but may not contain symbols or spaces.|`@tag (tag name)` |
|goto          |Plays from the specified tag a certain amount of times. |`@goto (tag name) (amount of times)` |