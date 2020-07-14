# Configuration

## Command line parameters
    Usage: {cmd |} ped [options] {files to edit}
    
    A tiny text editor in python by James P Goodwin.

    Options:
      -h, --help            show this help message and exit
      -f, --file_find       start in file find mode, optional args file find
                            pattern and text find pattern and recurse yes/no
      -c, --contrast        start display in higher contrast
      -r, --readonly        open file in read only mode
      -b BACKUPROOT, --backuproot=BACKUPROOT
                            directory root for backup dir, if exists will be used,
                            otherwise homedir will be used
      -d, --dumpkeymap      dump the default keymap to ~/.pedkeymap and default
                            kedefs to ~/.pedkeydef and exit

Note that you can launch the editor by piping a stream into it, this will create a streaming buffer that dynamically follows the output of the command you piped. See below under the F10 Shell command for more information.

All command line parameters can be defaulted by creating a file called ~/.pedopts and including them as they would appear on the command line in the file.

example ~/.pedopts file:

    --contrast



# Editor keyboard command mapping
    keystroke               action
    ---------------------   --------------------------------------------------------------------------
    alt-m or ctrl-k:        begin marking a span of characters
    alt-c or ctrl-r:        begin marking a rectangle of characters
    alt-l or ctrl-l:        begin marking lines
    keypad minus or ctrl-x: cut marked characters
    keypad plus or ctrl-c:  copy marked characters (also copies entire dialog prompt field)
    insert or ctrl-v:       paste marked characters (also works in dialog prompt fields)
    alt-g or ctrl-g:        goto a line by number
    alt-w or ctrl-s:        save current file
    alt-o or ctrl-w:        save current file to a different file
    ctrl-f:                 show full name of current buffer, or toggle follow mode in a streaming buffer
    alt-f:                  find files or search within files
    alt-b:                  buffer list, switch buffers directly
    all-d:                  kill the current buffer
    alt-u:                  undo
    alt-k:                  kill current window
    alt-z:                  zoom current window
    alt-x:                  exit and save all
    esc:                    exit without saving
    alt-p:                  previous buffer
    alt-n:                  next buffer
    alt-e:                  edit a new file
    alt-h:                  split the current window horizontally
    alt-v:                  split the current window vertically
    tab:                    indent from the current position to the next tab stop
                            if lines are selected then indent the set of lines
    shift-tab:              un-indent from the current position or the nearest blank space to the left
                            if lines are selected then un-indent the set of lines
    up arrow, down arrow,
    left arrow, right arrow,
    page up, page down:     move cursor in file
    up arrow:               in prompt fields in dialogs goes back through previous entries with wrap around
    down arrow:             in prompt fields clears the input
    ctrl-right arrow:       move to the end of the next (or current) word
    ctrl-left arrow:        move to the start of the previous (or current) word
    home:                   once beginning of line, twice top of window, three times top of file
    end:                    once end of line, twice end of window, three times end of file
    F10:                    run shell command capture output in a buffer
    Shift F10:              open files from sftp
    F2:                     refresh the screen
    F5:                     search forward
    Shift F5:               search backward
    F6:                     search and replace
    F3:                     search again
    F4:                     next window
    F7:                     transfer clipboard to x clipboard (if xclip is installed)
    F8:                     transfer clipboard from x clipboard (if xclip is installed)
    F9:                     toggle recording of keyboard macro
    alt-a,F11:                    play back keyboard macro
    alt-i,F1:               this help page is inserted in a buffer


# Dialog keyboard reference

    tab,shift-tab           move forward or back between controls in a Dialog
    esc                     cancel the dialog
    enter                   if a button has focus exit with that action, in 
                            a list or file browse component select the current line and move to the next field, 
                            entry field accept current contents and move to the next field
    spacebar                on items that have choices toggles through choices
    down arrow,up arrow     in edit fields up arrow goes back through previous entries in this session
                            down arrow will erase the current entry field
    key                     buttons may have key bindings for keyboard shortcuts will exit with that action
    left-mouse-click        make the control current, if button then exit with that action

# Main Editor screen
![Main Editor Screen Image](https://github.com/jpfxgood/ped/blob/master/images/editor_screen.png)

The design of the main editor screen was to give as much screen real-estate to the files being edited with minimal "chrome." ped supports opening and editing multiple files in multiple frames. The current frame has a highlighted header bar. The header bar of each frame has the following information from left to right: number of lines in the file, current cursor line in file, current cursor position in the line, an asterisk or blank to indicate if the file is modified or not, the full path of the file being edited, an indicator REC when in keyboard macro recording mode, PBK when in macro playback mode, or blank. Frames a separated by a single vertical line on the left.

The current frame can be split using the Alt-v for vertical or Alt-h for horizontal, the current buffer for the frame can be cycled with Alt-p for previous and Alt-n for next buffer. Alt-k will delete the current frame and will automatically take over the space for another frame and switch to it. Alt-d will close the buffer being edited in the frame and move to the next buffer, if that buffer was also being viewed in other frames they will be deleted and the frames adjusted. Alt-z will zoom the current frame removing all the others. Alt-b will show the Buffer dialog and allow you to choose a buffer for the current frame. Alt-e will open the File dialog and will let you open a new buffer and make it current in the current frame. Alt-j toggles the current buffer from clipping lines in the frame to wrapping at the width.

The F4 key moves through the frames sequentially, clicking the mouse in a frame will make it the current frame and moves the cursor to the location clicked. Clicking and dragging and releasing inside a frame will mark all of the swiped text (sorry there is no feedback during mouse movement).

The arrow keys move the cursor around in the current buffer and frame, Ctrl-right and Ctrl-left move one word at a time left and right, Page Up and Page Down move one page at a time. End goes first to the end of the line, then End of the screen, then end of the file, Home works similarly, any intervening navigation resets the behavior. Alt-g launches the Goto dialog and allows you to jump to a line in the current buffer by number. F5 launches the Search dialog to find text with Python regular expressions in the current buffer. F6 launches the Search and Replace dialog allowing you to replace text matching a Python regular expression in the current buffer.

Typing at the current position inserts text or deletes the current marked text and begins inserting text. Backspace deletes the character before the cursor, Del deletes the character under the cursor.

Alt-m marks text in a span following the cursor position. Alt-l marks text in complete lines following the cursor. Alt-c marks text in a column across lines. Ctrl-c or '+' on your numeric keypad will copy the marked text. Ctrl-x or '-' on your numeric keypad will cut the marked text. Ctrl-v or Ins will insert the text on the clipboard. The insertion will follow the shape of the original mark, so column cut text will insert itself across multiple lines in a column for example. '+' and '-' with no mark are short cuts for copy the current line and cut the current line respectively.

Alt-u undoes the last editor action, the undo history goes back to the start of editing the buffer or the last save.

You can start recording a keyboard macro by pressing F9, end recording by pressing F9 again. You can play the macro by pressing F11 or Alt-a.

You can transfer the system clipboard to the current editor clipboard by pressing F8, F7 transfers the current editor clipboard to the system clipboard.

F10 will launch the Shell command dialog where you can type any shell command and it will be executed and it's output will stream into a new buffer. If the command generates a lot of output the buffer will continue to update dynamically. If you press CTRL-F in this buffer it will toggle follow mode which keeps the screen position updated to the current end of the file so you can see the latest output. If you want to follow the contents of a log or file you can do a command like "tail -f filename.log" as the command.

Alt-f will launch the File find dialog which can be used to find files by name patterns or by searching their contents with python regular expressions.

Shift-F10  will launch the SFTP File Manager dialog which will allow you to manage and transfer files to and from an SFTP server.

Alt-w or Ctrl-s will save the current buffer in the frame. Alt-x will attempt to save all modified buffers before exiting. If a file has been modified outside of the editor you will be prompted to approve overwriting those changes. Esc will exit the editor without saving, it will warn you if you have modified buffers and you can cancel the exit.

You can see the help for the editor in a buffer by pressing F1 or Alt-i. 

# Goto dialog
![Goto Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/goto_dialog.png) 

The Goto dialog allows you to enter a line number from 0 to number of lines minus 1 to jump to in the current buffer in the current frame.  

# File open dialog
![File Open Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/file_open.png)   

The file open dialog shows up if the editor is started with no arguments or without piped input and when invoked for opening a new file in the editor or saving the current buffer under a new name.

The "Path:" control shows the path that is currently being viewed, you can type in an absolute path into this field. It isn't very tolerant of typing in an invalid path, I think at the moment it just crashes.

The "Directory Listing:" control shows a list of the directories and files in the current path. Selecting a directory will change the "Path:" to that directory and refresh the "Directory Listing:" this is the safe way to move about in this dialog. Choosing a file will populate the "File:" field with that file name.

Typing a new filename that doesn't exist in the directory specified by "Path:" and choosing [OK] will create that file in that directory and open it.

If "File:" refers to an existing file in "Path:" then choosing [OK] will open it.

Choosing [CANCEL] will abandon the dialog and if it was launched by starting ped with no arguments the editor will exit.
 
# Buffer dialog
![Buffer Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/buffer_dialog.png)

The Buffer dialog allows you to choose among the current files you have open and make it the current file in the current frame. You can have the same buffer in multiple different frames. Modified buffers will have an asterisk next to them. 

# File find dialog
![File Find Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/file_find.png)

The file find dialog allows finding files matching a wildcard and searching their contents for regular expressions. Once a set of files is found you can browse those files and open them in a new buffer if you want.

The top component in the dialog labeled "Found" shows the list of files in the current path (or optionally it's subdirectories) that match the "File:" regular expression and have at least one line matching the "Contains:" regular expression if specified.

The middle component in the dialog labeled "Preview" is a read-only editor view of the file selected in the "Found" component, you can scroll around in the window using standard editor keys, some actions are disabled in this mode.

Regular expressions in this dialog (and in the editor in general) are Python regular expressions documented here: https://docs.python.org/2/library/re.html

The [Search] button re-runs the search with the current settings.

The [Open] button opens the file that is selected in the "Found" component.

The [Cancel] button exits the dialog without opening a file.

# Search and Replace
![Search Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/search_dialog.png)

The Search Dialog comes up when you search either forward or backwards. The Pattern field should be a [Python regular expression](https://docs.python.org/3/library/re.html) that will be used to match text in your current document starting from the current position. If the pattern is found the matching text will be marked. This means it can be copied, cut, or deleted. Pressing any navigation key will clear the mark. Searching again using the F3 key will mark the next matching string in that direction.

![Replace Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/replace_dialog.png)

The replace dialog works similarly except that you will also enter a string to replace the found text with. Remember, a Python regular expression could match variable amounts of text so you should consider this when using replace. Replace prompts you for each replacement and you have the option to say no don't replace this one, yes replace this one, replace all of the remaining or cancel the replace.

A search and replace is treated as a single undo action so if you mess up you can just undo it and go back and fix it.

# Shell command dialog
![Shell Command Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/shell_cmd.png)

The input to the Shell command dialog is a shell command that you want executed and the output of that command will be put into a new read only buffer and become the current buffer in your current editor frame. If the output is streaming the buffer will continue to update. CTRL-F in the buffer will toggle follow mode which will keep the screen position at the end of the growing file. One thing to consider is that depending on what you edited last the current directory for that shell will be different. If you want to be sure, be explicit about paths in your shell commands.

# SFTP File Manager dialog
![SFTP File Manager Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/sftp_dialog.png)

The SFTP dialog allows you to browse a remote file system using SFTP and get, put, or open (get and open), files. 

The SSH Username field is your username on the remote file system you're trying to access. SSH Password field is your password. SSH Path is an ssh path of the form ssh://hostname:port_number/directory/subdirectory. The SSH Directory Listing panel will show you the listing of files on the remote site. Choosing a DIR entry in that panel will change directories, a file entry will populate the SSH File field which is the remote file to act on with GET, PUT, or OPEN. 

The Local Path refers to the current path on the local machine and similarly the Local Directory Listing shows the current listing for that path on the local file system. Navigation and selection work the same.

The GET button will initiate a transfer from the current SSH Path and SSH File to the current Local Path and Local File. NOTE: You should manually enter a filename into the Local File field if you don't want to overwrite a file perhaps selected in the Local Directory Listing.

The PUT button initiates the transfer in the opposite direction with the same caveat for the SSH File field if you don't want to accidentally overwrite a remote file.

The OPEN button does a GET and then opens the file with the editor and makes it the current buffer in the current frame.

# Other Command Line Tools
## pyfind
     Usage: {cmd |} pyfind [options] {files to search}

     A python grep utility that uses python regular expressions

     Options:
       -h, --help            show this help message and exit
       -p PATTERN, --pattern=PATTERN
                             python regular expression to search for
       -f, --filenames       just print file names with matches
       -n, --numbers         print line numbers

## hex
     Usage: hex [options] {files to dump as hex}

     A hex dump utility for ped

     Options:
       -h, --help            show this help message and exit
       -n NUMCHUNKS, --numchunks=NUMCHUNKS
                             Number of 8 byte chunks to display
## pless
     A less replacement sort of, it launches the editor in read only mode on either a stream or a file

## train_keydef
     A tool to train a keydef file on a new platform, for example I used it on a macbook pro to create a usable mapping.

## keymap and keydef files

Since not everyone enjoys the Brief(TM) keybindings and to allow extensions to use other keys the default key definitions and key bindings can be overridden.

A key definition is a mapping of a sequence of raw ordinal values from curses to a canonical internal key event.

A key binding is a mapping of a canonical internal key event to an editor command or a command implemented by an extension.

On editor startup keydef is read from ~/.pedkeydef and the keymap is read from ~/.pedkeymap if they exist.

The --dumpkeymap option is used to create these files as a starting point for customization.

The structure of the keydef file is the following:
Lines of the structure: KEYTAB_{NAME}="string"
These lines define the symbolic names of the keys and what internal constant they represent.
Followed by lines of the structure: KEYDEF_{NAME}={ord,...ord(n)},KEYTAB_{NAME}
These lines define the mapping of the raw sequence of ordinals from curses to the symbolic KEYTAB name.

The structure of the keymap file is the following:
KEYMAP={CONTEXT NAME}
These lines set the context for the key mapping the contexts are {EDITOR,DIALOG,MANAGER}
EDITOR refers to keys interpreted in all editor windows directly.
DIALOG refers to keys interpreted by the dialog manager when a dialog has focus.
MANAGER refers to keys interpreted by the window manager which handles window splits and high level editor functions outside one editor window.
Lines following of the structure:
MAP=KEYTAB_{NAME},CMD_{NAME},KEYTAB_{NAME}
These lines map the KEYTAB_{NAME} key to the CMD_{NAME} command in the current context, and the returned key after command execution is usually KEYTAB_DLGNOP (do nothing) or KEYTAB_REFRESH (refresh the display).

## Extensions

ped will load extensions which follow the extension pattern from ~/.pedextension.

The extension is a python module with the following properties:
It implements two functions with the following signature and behavior:

    def ped_ext_info():
        """ return registration information for extension_manager """
        return ( "CMD_{NAME}", "{CONTEXT}", "KEYTAB_{NAME}", "KEYTAB_{NAME}", "{extension name}" )


    def ped_ext_invoke( cmd_id, target, ch ):
        """ do our thing with the target object """
        ret  = ext_action( target )
        return True                           

The ped_ext_info() entry point is called when the extension is first loaded and the tuple returned defines a new editor command and maps it to a key in the given context see the keymap documentation above.

The CMD_{NAME} can refer to an existing editor command in which case the intent of the extension is to either extend or replace that command. It can also be a brand new CMD_{NAME} and a new key mapping and it is intended to be a new capability that adds on to the editor.

The ped_ext_invoke() entry point is called when that keystroke happens and the CMD_{NAME} is invoked, target is the context object for the invocation so if {CONTEXT} was EDITOR it will be the Editor object that fired the CMD or it will be the EditorManager object for MANAGER and Dialog object for DIALOG. ped_ext_invoke should do whatever it wants during this execution and then return True to replace the default key handling or False to let the default key handling proceed.

# Backups and logs

The Editor creates a backup of each file you edit just before overwriting it on a save. The backups are saved at ~/.pedbackup/{the full original path of the file} by default, this can be overridden by the --backuproot command line option.

If the Editor should exit suddenly with an error message a log of the error and stacktrace will appear at ~/.pedbackup/ped.log this can be useful when filing an issue or fixing it.

Errors in the SFTP File Manager will log to ~/.pedbackup/ssh_mod.log which can be helpful if you are having issues connecting to an SFTP server or if you are filing an issue or fixing it.
