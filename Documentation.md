# Configuration

## Command line parameters
    Usage: {cmd |} ped [options] {files to edit}
    
    A tiny text editor in python by James P Goodwin.

    Options:
      -h, --help            show this help message and exit
      -f, --file_find       start in file find mode, optional args file find
                            pattern and text find pattern and recurse yes/no
      -s, --svn_browse      start in SVN browse mode, optional args path, file,
                            revision
      -c, --contrast        start display in higher contrast
      -r, --readonly        open file in read only mode
      -n, --newsbrowse      launch in news browse mode
      -b BACKUPROOT, --backuproot=BACKUPROOT
                            directory root for backup dir, if exists will be used,
                            otherwise homedir will be used
      -u USERNAME, --username=USERNAME
                            svn username
      -p PASSWORD, --password=PASSWORD
                            svn password
      -d, --dumpkeymap      dump the default keymap to ~/.pedkeymap and default
                            kedefs to ~/.pedkeydef and exit


All command line parameters can be defaulted by creating a file called ~/.pedopts and including them as they would appear on the command line in the file.

example ~/.pedopts file:

    --contrast --username=Foo --password=password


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
    ctrl-f:                 show full name of current buffer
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
    alt-s:                  display svn history and diff browser for current file/directory
    alt-r:                  read nntp news
    tab:                    indent from the current position to the next tab stop
                            if lines are selected then indent the set of lines
    shift-tab:              unindent from the current posiion or the nearest blank space to the left
                            if lines are selected then unindent the set of lines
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
    F2:                     refresh the screen
    F5:                     search forward
    Shift F5:               search backward
    F6:                     search and replace
    F3:                     search again
    F4:                     next window
    F7:                     transfer clipboard to x clipboard (if xclip is installed)
    F8:                     transfer clipboard from x clipboard (if xclip is installed)
    F9:                     toggle recording of keyboard macro
    alt-a,F11:              play back keyboard macro
    alt-i,F1:               this help page is inserted in a buffer
    left-mouse-click        move cursor to window and location
    left-mouse-drag         select text under cursor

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

# File open dialog
![File Open Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/file_open.png)   

The file open dialog shows up if the editor is started with no arguments or without piped input and when invoked for opening a new file in the editor or saving the current buffer under a new name.

The "Path:" control shows the path that is currently being viewed, you can type in an absolute path into this field. It isn't very tolerant of typing in an invalid path, I think at the moment it just crashes.

The "Directory Listing:" control shows a list of the directories and files in the current path. Selecting a directory will change the "Path:" to that directory and refresh the "Directory Listing:" this is the safe way to move about in this dialog. Choosing a file will populate the "File:" field with that file name.

Typing a new filename that doesn't exist in the directory specified by "Path:" and choosing [OK] will create that file in that directory and open it.

If "File:" refers to an existing file in "Path:" then choosing [OK] will open it.

Choosing [CANCEL] will abandon the dialog and if it was launched by starting ped with no arguments the editor will exit.
 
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
![Replace Dialog Image](https://github.com/jpfxgood/ped/blob/master/images/replace_dialog.png)

# SVN history browser
![SVN browser image](https://github.com/jpfxgood/ped/blob/master/images/svn_browser.png)

# NNTP news reader
![News Reader Image](https://github.com/jpfxgood/ped/blob/master/images/news_reader.png)
![News Reader Configuration](https://github.com/jpfxgood/ped/blob/master/images/news_config.png)

# AIM instant messaging extension
![AIM Instant Messaging Extension Image](https://github.com/jpfxgood/ped/blob/master/images/aim_chat_extension.png)

# Code xref/search extension
![Code XREF/search extension image](https://github.com/jpfxgood/ped/blob/master/images/xref_extension.png)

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


## xref

     Usage: xref [options] {files to cross reference}

     A quick xref for the ped editor

     Options:
       -h, --help            show this help message and exit
       -r, --recurse         Process directories recursively
       -v, --verbose         Output status while processing
       -p PATTERN, --pattern=PATTERN
                        File pattern to match
       -e EXCLUDE, --exclude=EXCLUDE
                        File path pattern to exclude
       -d DIRECTORY, --directory=DIRECTORY
                        Starting directory
       -n NUMTHREADS, --numthreads=NUMTHREADS
                        Number of threads to use indexing/querying
       -q QUERY, --query=QUERY
                        query a name

     NOTE: xref depends on the whoosh python full text search engine

