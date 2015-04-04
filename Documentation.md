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

