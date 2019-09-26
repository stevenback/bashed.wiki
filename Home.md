Welcome to the bashed wiki!
This page is mainly a place holder until more formal docs can be written.  


The bedit.sh or bashed script is a minimal ed style line editor that runs 'purely' inside the bash shell with no, or very limited, dependencies on external programs.

It is not meant to be a day to day editor, but a tool to recover a system when nearly everything is failing to work properly. 

The core syntax is based on the classic ed editor, but its at best a sub-set of the most commonly used features and does not replicate all the possible ed commands. There is sufficient similarity that any ed tutorial should give you the basic skills to use this editor without issue.

To Use:  
If you have sufficient writable disk space, you can just copy the bedit.sh script and execute it as a normal shell script.
If you do not have any writable disk space, then you can just paste the text of the file into a bash shell terminal. It will create a bash function named 'bed' that can be used as an editor command.

As a file:  
             ./bedit.sh filename [ -d ]        -d is for debug, normally not useful.  
as a bash command:  
             bed filename  

Once in the editor you will get a prompt like:  
Load: <filename>  
1>   

The number before the '>' is your current line number. Some commands will default to use this line number. It also
indicates where an 'append' or 'insert' will start.

Commands are formatted as  
[#,# | /pattern/]L[parameter]  
Where:  
     #,# is a number range, with 1 being the top of the buffer, '$' being the bottom, and '.' being the current line.
                            Any number larger than the number of lines in the buffer is rounded down to buffer size.
              +# and -# allows relative to the current line can be specified. 
     /pattern/  searches for the 1st occurrence of 'pattern' and makes that the current line.
                            Sorry at this time REGEX is not supported.  
     $ is short hand for last line in buffer  
     . is short hand for current line.  
     Range is optional, if not given, then commands will use the 'range' of CurrentLine to CurrentLine  
     Not all commands support 'parameters' see individual commands for meaning.  
     L is a single letter name of a command from the list bellow.  
Commands:  
* 'a'      append mode.  
      Enter append mode, in this mode text entered will be inserted the line AFTER the current line.  
            (unless file is empty)
      To exit append mode, enter a line with '.' by itself.   
      Sorry at this time there is no easy way to create lines that are just '.'s. Try putting a placeholder symbol then 
      replace is with the substitute command.
      Specifying a 'range' before the 'a' will set current line to the top of that range.  
* 'c'      Change mode.  
      This is like the append/insert mode, but will not add new lines to the buffer, but rather overwrite existing lines.
      starts at the current line.  
* 'd'      Delete  
      This will delete the range given, or just just the current line if no range is given.  
* 'e'      Edit file by appending to current buffer.
      This will load a file into the end of the current buffer. Range is ignored   
      As a extra alternative use. If the first character is '<' then the rest of the line will be treated as a shell command and the stdout of that command will be appended to the current buffer. 
      So:  
         e filename: Will append that file into the current buffer   
         e <ls       Will append a list of the files in current directory to the buffer. (if 'ls' has permission)  
* 'i'      Insert mode.
      Enter Insert mode, in this mode text entered will be inserted the line BEFORE the current line.  
            (unless file is empty)
      To exit append mode, enter a line with '.' by itself.   
      Sorry at this time there is no easy way to create lines that are just '.'s. Try putting a placeholder symbol then 
      replace is with the substitute command.  
      Specifying a 'range' before the 'i' will set current line to the top of that range
      The 'a' and 'i' commands are very alike, but you use the 'i' command if the current line is '1' and you want to 
      insert text above the top line. And you use the 'a' command if the current line is at the end of the buffer and you 
      want to insert text bellow the bottom line.  
* 'm'      Move range
      Moves a 'range' of lines to a destination. The parameter after the 'm' must be a line number that is the destination.  
* 'n'       Print range
      Print lines in the rage,  with the number number for easy identification. The listing will start with a header indicating the range and the current line. Current line will also be marked with an '*' before the line number.  
* 'p'      Print range
      Prints lines in the range. If a parameter of '=' is given, then it will add line numbers in a manner similar to the 'n' command. Typical use is '1,$p' will print buffer from top to current line number.  
* 's'     Substitute /src/dest/[g]
     Replaces occurrences of 'src' with 'dest' over the given range. (or current line if no range given)
     At this time there is no support the REGEX and no way to replace '/' as the pattern separator.
     if 'g' is given at the, then all occurrences of src on each line is replaced, otherwise just the first.  
* 't'      Transcribe (because 'c' was already taken up so couldn't use is for 'copy')
     Makes a copy of range and puts it in destination, basically same as 'm' but doesn't delete the original lines.
* 'w'      Write [filename]|[!]
     Writes the current buffer to the filesystem.
     If a filename is given as a parameter, it will attempt to write to that filename and change the 'working' filename to that new one.  
     If the file is read-only, using 'w!' will attempt to change the mode temporally to one that can be written too. But this will fail if you don't have permission to perform that action.  
* 'q'       quite [!]
      Quits the editor, but will warn you if the buffer has been modified. Use 'q!' to force quit.  
* 'X'       Debug toggle
      there just for developers.


     






