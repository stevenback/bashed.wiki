Welcome to the bashed wiki!
This page is mainly a place holder until more formal docs can be written.


The bedit.sh or bashed script is a minimal ed style line editor that runs 'purely' inside the bash shell with no, or very limited, dependencies on external programs.

It is not meant to be a day to day editor, but a tool to recover a system when nearly everything if failing to work properly. 

The core syntax is based on the classic ed editor, but its at best a sub-set of the most commonly used features and does replicate all the possible ed commands. There is sufficient similarity that any ed tutorial should give you the basic skills to use this editor without issue.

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
indicates with an 'append' or 'insert' will start.

Commands are formatted as
[#,# | /pattern/]L[parameter]
Where:
     #,# is a number range, with 1 being the top of the buffer, '$' being the bottom, and '.' being the current line.
                            Any number larger than the number of lines in the buffer is rounded down to buffer size.
     /pattern/  searches for the 1st occurrence of 'pattern' and makes that the current line.
                            Sorry at this time REGEX is not supported.
     $ is short hand for last line in buffer
     . is short hand for current line.
     Range is optional, if not given, then commands will use the 'range' of CurrentLine to CurrentLine
     Not all commands support 'parameters' see individual commands for meaning.
     L is a single letter name of a command from the list bellow. 
Commands:
* 'a'      append mode. 
      Enter append mode, in this mode text entered will be put on the line AFTER the current line. (unless file is empty)
      To exit append mode, enter a line with '.' by itself. 
      Sorry at this time there is no easy way to create lines that are just '.'s. Try putting a placeholder symbol then replace is with the substitute command. 
* 'c'      Change mode.
      This is like the append/insert mode, but will not add new lines to the buffer, but rather overwrite existing lines.
      starts at th


