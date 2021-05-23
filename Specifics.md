# CliFM Specifics

---

## Environment

The following variables are read at initialization time:

`CLIFM_FILE_COLORS`: A colon separated list of file type color codes in the same form specified above in the COLOR CODES section

`CLIFM_EXT_COLORS`: Same as above, but for file extensions

`CLIFM_IFACE_COLORS`: Same as above, but for different element of ClIFM's interface

`CLIFM_FILTER`: Define a file filter. If set, this variable overrides the Filter option in the configuration file

Except when running in stealth mode, CliFM sets the following environment variables:

`CLIFM`: This variable is set to 1 to let other programs know they were spawned by CliFM

`CLIFM_PROFILE`: This variable is set to the current profile of CliFM (if using two or more instances of CliFM under different profiles, the last onw will be used). Specially useful to develop CliFM plugins on a per profile basis.

`CLIFM_SELFILE`: The path to the current selection file.

`CLIFM_BUS`: This variable contains the path of a pipe by means of which plugins can talk to CliFM. Just write to the pipe and CliFM will hear and handle the message immediately after the plugin's execution. If the message is a path, CliFM will run the open function, changing the current directory to the new path, if a directory, or opening it with the resource opener, if a file. Otherwise, if the message is not a path, it will be taken and executed as a command. Examples:

`echo "/tmp" > "$CLIFM_BUS"` tells CliFM to change the current directory to /tmp

`echo "s *.png" > "$CLIFM_BUS"` makes CliFM select all files in the current directory ending with ".png"

The pipe (`CLIFM_BUS`) is deleted immediately after the execution of its content and recreated before running any other plugin.

---

## Files

**NOTE**: If `$XDG_CONFIG_HOME` is not set, `$HOME/.config/` is used instead.

`CONFIGURATION FILE`

The configuration file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/clifmrc`.  Here you can permanently set up CliFM options, add aliases and some prompt commands (which will be executed immediately before each new prompt line). Just recall that in order to use prompt commands you must allow the use of external commands. See the `-x` option and the `ext` command.

A description for each option in the configuration file can be found in the configuration file itself.

`PROFILE FILE`

The profile file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/profile.cfm`.  In this file you can add those commands you want to be executed at startup. You can also permanently set here some custom variables, ex: `dir="/path/to/folder"`. This variable may be used as a shortcut to that folder, for instance: `cd $dir`. Custom variables could also be temporarily defined via the command prompt: Ex: `user@hostname ~ $ var="This is a test"`. Temporary variables will be removed at program exit.

`KEYBINDINGS FILE`

The keybindings file is `$XDG_CONFIG_HOME/clifm/keybindings`. This file is used to specify the keyboard shortcuts used for some ClifM's functions. The format for each keybinding is always `keyseq:function`, where `keyseq` is an escape sequence in GNU emacs style. A more detailed explanation can be found in the keybindings file itself.

`PLUGINS DIRECTORY`

The directory used to store programs or scripts pointed to by actions (in other words, plugins) is `$XDG_CONFIG_HOME/clifm/scripts`.

`COLORS DIRECTORY`

This directory, `$XDG_CONFIG_HOME/clifm/colors`, contains available color schemes as files with a `.cfm` extension. You can create as many color schemes as you want by just dropping them in this directory. The default color scheme file (`default.cfm`) could be used as a guide.

`ACTIONS FILE`

The file used to define custom actions is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/actions.cfm`.

`MIMELIST FILE`

The mime list file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/mimelist.cfm`. It is a list of filetypes and file extensions and their associated applications used by `Lira`.

`BOOKMARKS FILE`

The bookmarks file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/bookmarks.cfm`. Just the list of the user's bookmarks used by the bookmarks function.

`HISTORY FILE`

The history file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/history.cfm`.  A list of commands entered by the user and used by the history function.

`COMMANDS LOG FILE`

The commands logs file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/log.cfm`. The file contains a series of fields separated by a colon in the following way: `date:user:current_dir:command`. All commands executed as external will be logged.

`MESSAGES LOG FILE`

The messages log file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/messages.cfm`. A file containing a list of system messages, either errors, warnings, or simple notices. The messages log format is: `[date] message`.

`KANGAROO DATABASE`
The directory jumper database is stored in `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/jump.cfm`.
