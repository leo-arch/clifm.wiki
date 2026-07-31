# Clifm Specifics

## Table of contents
* [Environment](#environment)
* [Files](#files)
* [_Kangaroo_, the directory jumper](#kangaroos-frecency-algorithm)
* [_Lira_, the file opener](#file-opener)
* [Handling MIME types](#a-note-about-mime-types)
* [Tab completion](#tab-completion)
* [_Gemini_, the auto-suggestion system](#auto-suggestions)
* [Syntax-highlighting](#syntax-highlighting)
* [Actions/plugins](#actions)
* [Autocommands](#autocommands)
* [Workspaces](#workspaces)
* [_Etiqueta_, the files tagging system](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files)
* [Profiles](#profiles)
* [Light mode](#light-mode)
* [Read-only mode](#read-only-mode)
* [Stealth mode](#stealth-mode)
* [Disk usage analyzer mode](#disk-usage-analyzer)
* [Desktop notifications](#desktop-notifications)
* [Security](#security)
* [Tiling WM's and terminal multiplexers](#a-note-on-tiling-window-managers-and-terminal-multiplexers)

---

## Environment

The environment (if not running in [secure environment mode](https://github.com/leo-arch/clifm/wiki/Specifics#a-secure-environment)) is inherited from the currently running shell. Once in **clifm**, use [**env**(1)](https://www.unix.com/man-page/posix/1posix/env/) to get the list of currently set environment variables.

The following variables are read (if set) at initialization time:

| Variable name | Description |
| --- | --- |
| `CLIFM_FILE_COLORS` | A colon separated list of file type color codes.<sup>1</sup> |
| `CLIFM_EXT_COLORS` | Same as above, but for file extensions.<sup>1</sup> |
| `CLIFM_IFACE_COLORS` | Same as above, but for different elements of [**clifm**'s interface](https://github.com/leo-arch/clifm/wiki/Introduction#interface).<sup>1</sup> |
| `CLIFM_DATE_SHADES` | A comma separated list of colors used to print timestamps according to the file's age.<sup>1</sup> |
| `CLIFM_SIZE_SHADES` | Same as above, but for file sizes.<sup>1</sup> |
| `NO_COLOR` / `CLIFM_NO_COLOR` | Instruct **clifm** to run colorless. |
| `CLICOLOR_FORCE` | Force **clifm** to use an 16-color palette (even if the terminal does not report color support). |
| `CLIFM_FORCE_COLOR` | Same as **CLICOLOR_FORCE**. Since 1.24.4, this variable accepts a specific color value (`8`, `16`, `256`, and `truecolor` or `24bit`). |
| `COLORTERM` | If set to either `truecolor` or `24bit`, **clifm** will attempt to run in 256-color mode (using the `default-256` color scheme), provided the `ColorScheme` option in the main config file is unset. |
| `CLIFM_PREVIEW_MAX_SIZE` | If running with `--preview`, or `PreviewMaxSize` is not set in the configuration file, no preview is generated for files larger than this value. The value must be specified in KiB (e.g., 2048 is read as 2 MiB). |
| `CLIFM_TEMPLATES_DIR` | Path to the file templates directory (used by the [`n` command](https://github.com/leo-arch/clifm/wiki/Introduction#n-new)). If unset, it falls back to **$XDG_TEMPLATES_DIR** (or `~/Templates` if unset). |
| `CLIFM_HISTFILE` | Path to a custom command history file. |
| `CLIFM_FILTER` | Define a [file filter](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters). If set, this variable overrides the `Filter` option in the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file). |
| `CLIFM_SUDO_CMD` | Name of the authentication program to use (used to mount an archive, by the `prepend-sudo` function (bound by default to <kbd>Alt+v</kbd>) or to launch a new instance as root (`X` command). If not set, defaults to `sudo` (or `doas`, if compiled on OpenBSD). Example: `CLIFM_SUDO_CMD=doas clifm`. |
| `SHELL` | An absolute path to the shell used by **clifm** to run external commands. Only shells defined in `/etc/shells` are allowed. |
| `CLIFM_SHELL` | Same as `SHELL`, but specific to **clifm** (takes precedence over `SHELL`). |
| `TERM` | Terminal type for which output is to be prepared. |
| `TMPDIR` | Path to a directory where temporary files will be created. |
| `CLIFM_TMPDIR` | Same as `TMPDIR`, but specific to **clifm** (takes precedence over `TMPDIR`). |
| `FZF_DEFAULT_OPTS` | Options to be passed to FZF (if used for tab completion). |
| `LS_COLORS` | If running with `--lscolors`, read colors from this variable. |
| `TIME_STYLE` | If set from neither `--time-style` nor `TimeStyle` (in the configuration file) use this time style for the [long view](https://github.com/leo-arch/clifm/wiki/Common-Operations#longdetail-view-mode). See [Time styles](https://github.com/leo-arch/clifm/wiki/Common-Operations#time-styles) for more information. |
| `CLIFM_TIME_STYLE` | Same as `TIME_STLYE`, but specific to **clifm** (takes precedence over `TIME_STYLE`). |
| `PTIME_STYLE` | If set from neither `--ptime-style` nor `PTimeStyle` (in the configuration file) use this time style for the `p/pp` command and the `--stat`/`--stat-full` command-line switches. See the [`p` command](https://github.com/leo-arch/clifm/wiki/Introduction#p-prop) for information about available styles. |
| `CLIFM_COLUMNS` | Number of terminal columns |
| `CLIFM_LINES` | Number of terminal lines |
| `CLIFM_MIMETYPES_FILE` | (since 1.23.6) Set a custom [mimetypes file](https://github.com/leo-arch/clifm/wiki/Specifics#a-note-about-mime-types) instead of the default (`~/.config/clifm/mime.types` or `~/.mime.types`) |

<sup>1</sup> Consult the [colors section](https://github.com/leo-arch/clifm/wiki/Customization#colors) for more information.

Except when running in [stealth mode](https://github.com/leo-arch/clifm/wiki/Advanced#stealth-mode), **clifm** sets the following environment variables:

| Variable name | Description |
| --- | --- |
| `CLIFM` | Path to the configuration directory (by default `~/.config/clifm/profiles/default`). By inspecting this variable other programs can find out if they were spawned by **clifm**. It can also be used to quickly jump to the configuration directory: `cd $CLIFM` or just `$CLIFM`. |
| `CLIFMRC` | Path to the main configuration file (by default `~/.config/clifm/profiles/default/clifmrc`). |
| `CLIFM_PID` | **Clifm**'s process ID (current instance). |
| `CLIFM_VERSION` | Version number of **clifm**'s running instance. |
| `CLIFM_VIRTUAL_DIR` | Path to the currently used virtual directory only if (and while) the [virtual directory](https://github.com/leo-arch/clifm/wiki/Advanced#virtual-directories) function is executed. |
| `SHLVL` | Incremented by one each time a new shell is started. |
| `CLIFMLVL` | Same as `SHLVL`, but specific to **clifm**. |

If `Notifications` is set to `false` for the current prompt (see the [prompt page](https://github.com/leo-arch/clifm/wiki/Customization#the-prompt) for more information), the following environment variables are set to the corresponding value, allowing the prompt string itself to handle this information:

| Variable name | Description |
| --- | --- |
| `CLIFM_STAT_SEL` | Current number of selected files |
| `CLIFM_STAT_TRASH` | Current number of trashed files |
| `CLIFM_STAT_ERROR_MSGS` | Current number of error messages |
| `CLIFM_STAT_WARNING_MSGS` | Current number of warning messages |
| `CLIFM_STAT_NOTICE_MSGS` | Current number of notice messages |
| `CLIFM_STAT_AUTOCMD` | `1` if there is an autocommand for the current directory, `0` otherwise (since 1.26.5) |
| `CLIFM_STAT_WS` | Current workspace number |
| `CLIFM_STAT_EXIT` | Exit code of the last executed command |
| `CLIFM_STAT_ROOT` | `1` if user is root (UID = 0), `0` otherwise |
| `CLIFM_STAT_STEALTH` | `1` if running in stealth mode, `0` otherwise |

**Note**: Besides these environment variables, escape codes for state information are also available. See the prompt section referenced above.

When running a plugin (since `1.20.4`), the following environment variables are set (and immediately unset after the plugin's execution):

| Variable name | Description |
| --- | --- |
| `CLIFM_BUS` | The path to a pipe by means of which plugins can talk to **clifm** (consult the [plugins section](https://github.com/leo-arch/clifm/wiki/Advanced#plugins) for more information) |
| `CLIFM_TMP_DIR` | (since 1.28.10) Set to **clifm**'s temporary directory (usually `/tmp/clifm-$USER`) |
| `CLIFM_COLOR_SCHEME` | Set to the name of the current color scheme. |
| `CLIFM_COLORLESS` | Set to **1** if running without colors. Unset otherwise. |
| `CLIFM_CUR_WS` | Set to the current workspace number. |
| `CLIFM_DIRS_FIRST` | Set to **1** if `group-dirs` is set to `first`. Unset otherwise. |
| `CLIFM_FILE_COUNTER` | Set to **1** if `files-counter` is enabled. Unset otherwise. |
| `CLIFM_FILE_FILTER` | Set to the file filter string. Unset if no file filter is set. |
| `CLIFM_FILTER_REVERSE` | Set to **1** if `filter-reverse` is set. Unset otherwise (or if no file filter is set). |
| `CLIFM_FOLLOW_LINKS` | Set to **1** if `follow-symbolic-links` is enabled. Unset otherwise. |
| `CLIFM_LIGHT_MODE` | Set to **1** if `light-mode` is enabled. Unset otherwise. |
| `CLIFM_LINE` | When [running a plugin via a keybinding](https://github.com/leo-arch/clifm/wiki/Advanced#b-keybindings-for-plugins), this variable holds the content of the current line buffer (for a usage example see the [xclip.sh plugin](https://github.com/leo-arch/clifm/blob/master/plugins/xclip.sh)). |
| `CLIFM_LONG_VIEW` | Set to **1** if `long-view` is enabled. Unset otherwise. |
| `CLIFM_MAX_FILES` | Set to MAX_FILES if `max-files` is set. Unset otherwise. |
| `CLIFM_ONLY_DIRS` | Set to **1** if `only-dirs` is enabled. Unset otherwise. |
| `CLIFM_PLUGINS_HELPER` | Set to the path to the `plugins-helper` file. |
| `CLIFM_PROFILE` | Set to the name of the current profile. |
| `CLIFM_SEL_FILES` | Set to the number of currently selected files (unset if there are no selected files). |
| `CLIFM_SELFILE` | The path to the current selections file. |
| `CLIFM_SHOW_HIDDEN` | Set to **1**-**3** (`true`, `first`, and `last` respectively) if `show-hidden` is enabled. Unset otherwise. |
| `CLIFM_SORT_REVERSE` | Set to **1** if `sort-reverse` is enabled. Unset otherwise. |
| `CLIFM_SORT_STYLE` | Set to the current sort method. |
| `CLIFM_TRASH_FILES` | Set to the number of currently trashed files (unset if there are no trashed files). |
| `CLIFM_TRUNCATE_NAMES` | Set to **1** if `truncate-names` is enabled. Unset otherwise. |

---

## Files

### New extension for configuration files

Up to version 1.6, most config files (exception made of `clifmrc`, the main configuration file) used the `.cfm` file extension. However, in order to avoid conflicts with [ColdFusion Markup Language](https://en.wikipedia.org/wiki/ColdFusion_Markup_Language) files, which uses the same file extension, we moved to a different and unused file extension: `.clifm`.<sup>1</sup>

<sup>1</sup> For more details see [this issue](https://github.com/leo-arch/clifm/issues/146).

#### Automatic transition (recommended)

Those already using previous versions of **clifm** will be asked, after installing and running the latest version for the first time, whether they want to automatically rename their configuration files using the new file extension. Files will only be renamed, so that nothing will be lost and the transition should be as smooth as possible.

**Note**: In case some keyboard bindings do not work, restart **clifm**.

#### Manual transition

In case you wish to perform the transition manually instead, follow these steps:

1. Run **clifm**, and after being asked whether to automatically rename configuration files, press `n`. **Clifm** will then start as usual, using the new configuration files. Old configuration files will be kept, but will not be read.
2. cd to the appropriate directories (those containing `.cfm` files, i.e, `clifm`, `clifm/colors`, and `/clifm/profiles`)
3. Bulk rename old `.cfm` files as `.clifm` files (new config files will be replaced by the old ones, but using now the new names): 
```sh
br *.cfm
```

or, file by file:
```sh
m FILE.cfm FILE.clifm
```
4. Restart **clifm**

---

#### CONFIGURATION FILE

The [main configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc) is looked up in these places (and in this order):

1. `-c`,`--config-file` switch
2. **$CLIFMRC** variable
3. `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/clifmrc` directory

If **$XDG_CONFIG_HOME** is not set, `$HOME/.config` is used instead. If running with secure-environment (via either `--secure-cmds`, `--secure-env`, or `--secure-env-full`) no environment variable is read, so that the home directory is taken from the password database (via **getpwuid**(3)).

**PROFILE** is by default `default` (unless set via the `-P`,`--profile` command-line switch).

In this file you can permanently set up **clifm** options, define [aliases](https://github.com/leo-arch/clifm/wiki/Customization#aliases), [prompt commands](https://github.com/leo-arch/clifm/wiki/Customization#profile-and-prompt-commands), and [autocommands](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands).

Access the configuration file via the [`config` command](https://github.com/leo-arch/clifm/wiki/Introduction#config) or pressing <kbd>F10</kbd>.

The following is the list of options provided by the configuration file:

| Option | Default value | Description |
| --- | --- | --- |
| `ApparentSize` | _true_ | Display logical file sizes (apparent size) instead of physical sizes (actual disk usage). |
| `Autocd` | _true_ | If set to _true_, a command name that is the name of a directory is executed as if it were the argument to the [`cd` command](https://github.com/leo-arch/clifm/wiki/Introduction#cd): `DIR` works just like `cd DIR`. |
| `AutoLs` | _true_ | List files automatically after changing the current directory |
| `AutoOpen` | _true_ | If set to _true_, a command name that is the name of a file is executed as if it were the argument to the [`open` command](https://github.com/leo-arch/clifm/wiki/Introduction#o-open): `FILE` works just like `open FILE`. |
| `AutoSuggestions` | _false_ | If set to _true_, enable the [auto-suggestion system](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions). See also the `SuggestFiletypeColor` and `SuggestionStrategy` options. |
| `CaseSensitiveList` | _false_ | Enable case sensitive listing for files in the current directory. |
| `CaseSensitiveDirJump` | _false_ | Enable case sensitive lookup for the [directory jumper](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroos-frecency-algorithm) function (via the [`j` command](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-je)). |
| `CaseSensitivePathComp` | _false_ | Enable case sensitive completion for filenames. |
| `CaseSensitiveSearch` | _false_ | Enable case sensitive searching (via the [quick search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching) function). |
| `CdOnQuit` | _false_ | Write the last visited directory to `$XDG_CONFIG_HOME/clifm/.last` to be later accessed by the corresponding [shell function](https://github.com/leo-arch/clifm/wiki/Advanced#cd-on-quit) at program exit. |
| `Classify` | _true_ | If running with colors, append directory indicator and file counter to directories. If running without colors (via the `--no-color` command-line option), append file type indicator at the end of filenames._<sup>1</sup>_ Bear in mind that when running in light mode the check for executable files will not be performed, and thereby no indicator will be added to executable files. Note: Setting this option to `false` disables the file counter as well. |
| `ClearScreen` | _true_ | Clear the screen before listing files. Possible values: `true`, `false`, and `internal` (restrict this behaviour to internal commands only: shell commands will not clear the screen). Note that, if set to `internal`, the current list of files will not be refreshed even if an external command creates, removes, or renames a file in the current directory. |
| `ColorLinksAsTarget` | _false_ | Symbolic links are colored according to the target file. An indicator character (`@`) is placed at the beginning of the name to mark it as a symbolic link (note that this character is not printed if the file is selected or if icons are enabled). |
| `ColorScheme` | _default_ | [Color schemes](https://github.com/leo-arch/clifm/wiki/Customization#colors) are stored in the colors directory. By default, the `default` color scheme is used. Visit https://github.com/leo-arch/clifm-colors to get some more. |
| `cpCmd` | _0_ | Set the default copy command. Available options are: `0` = `cp -iRp`, `1` = `cp -Rp`, `2` = `advcp -giRp`, `3` = `advcp -gRp`, `4` = `wcp`, and `5` = `rsync -avP`. Options 2-5 include a progress bar for the copy command. |
| `DefaultAnswer` | _empty_ | A command separated list of fields specifying default answers for specific confirmation prompts. Consult the [configuration file itself](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc) for more information. |
| `Dirhistignore` | _unset_ | A regular expression to exclude directories from the directory history list (including the jump database). For example, use `^/home/user/Downloads.*\|^/media.*` to exclude the `~/Downloads` and `/media` directories (including all subdirectories). |
| `DirhistMap` | _false_ | If set to _true_, print a map of the current position in the directory history list, showing previous, current, and next entries. |
| `DiskUsage` | _false_ | Print disk usage of the filesystem where the current directory resides (in the form `FREE_PERCENTAGE (FREE/TOTAL) FS_TYPE DEV_NAME)`. |
| `ExternalCommands` | _true_ | Should **clifm** be allowed to run external, shell commands? |
| `FastMagic` | _true_ | Use [`Moira`](https://github.com/leo-arch/clifm/wiki/FastMagic), the built-in file type identification module, before falling back to `libmagic`. Available since version 1.27.15. |
| `FileCounter` | _true_ | Display the number of files contained by a directory next to the directory name (see the [interface section](https://github.com/leo-arch/clifm/wiki/Introduction#interface)). However, this feature might slow things down when, for example, listing files on a remote server. The file counter can be disabled here, via the `--no-file-counter` option, or using the [`fc` command](https://github.com/leo-arch/clifm/wiki/Introduction#fc) while in the program itself. The `Classify` option must be set to `true`. |
| `Filter` | _unset_ | Use a regular expression to [filter filenames](https://github.com/leo-arch/clifm/wiki/Advanced#file-filters) when listing files. Example: `!.*~$` to exclude backup files (ending with ~), or `^\.` to list only hidden files. |
| `FollowSymlinks` | _true_ | Dereference symbolic links when listing files. |
| `FuzzyMatching` | _true_ | Enable fuzzy matching for filename/path completions and suggestions. |
| `FuzzyAlgorithm` | _2_ | Either `1` (faster, but not Unicode aware) or `2` (slower, Unicode aware). Bear in mind, however, that `2` will falback to `1` if the qeury string contains no Unicode characters. |
| `FzfPreview` | _true_ | Enable file previews for tab completion ([fzf mode](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions) only) via [`shotgun`](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun). Set to `hidden` to start with the preview window hidden (toggle it via <kbd>Alt+p</kbd>). |
| `Histignore` | _^[q,Q]$\|^quit$\|^exit$\|^ .*\|^#.*\|^[0-9]+$\|^\\.+$_ | A regular expression to exclude command lines from the commands history list. The default value excludes: 1. exit commands (`q`, `Q`, `exit`, `quit`), 2. commands starting with a space character, 3. commented lines, 4. single numbers (ELNs), and 5. commands consisting only of dots (`.`, `..`, and backdir expressions (three or more consecutive dots). |
| `Icons` | _false_ | Enable/disable icons. |
| `IconsGap` | _1_ | Number of spaces between icons and filenames. Valid values: 0, 1, 2. |
| `InformAutocmd` | _prompt_ | Inform about [autocommand options](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands) set for the current directory. Available values: `none`, `mini`, `short`, `long`, `full`, and `prompt`. A more detailed description can be found in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc) itself. |
| `LightMode` | _false_ | Enable the light mode to get some extra performance. See the [speed and performance](https://github.com/leo-arch/clifm/wiki/Specifics#speed-and-performance) section for details. |
| `LinkCreationMode` | _relative_ | Symbolic link creation mode for the [`l` command](https://github.com/leo-arch/clifm/wiki/Introduction#l-le). Supported values: `absolute`, `relative`, `literal`. |
| `ListingMode` | _0_ | How should files be listed. This option accepts two values: `0` (vertically - `ls(1)`-like), and `1` (horizontally). |
| `LongViewMode` | _false_ | List files properties next to filenames instead of just filenames. |
| `LogMsgs` | _false_ | Log errors and warnings generated by **clifm**. See the [`log` command](https://github.com/leo-arch/clifm/wiki/Introduction#log) for more information. |
| `LogCmds` | _false_ | Log commands entered in the command line. See the [`log` command](https://github.com/leo-arch/clifm/wiki/Introduction#log) for more information. |
| `MaxFilenameLen` | _25%_ | Maximum filename length for displayed files. Filenames larger than `MaxFilenameLen` will be truncated with a tilde. If unset (or set to -1), no filename is truncated (same as `TruncateNames=false`). If set to a percentage, use that fraction of terminal columns. |
| `MaxConfirmFiles` | _auto_ | (Since 1.28.12) Maximum number of filenames displayed in confirmation prompts (e.g., when trashing or removing files). Supported values: `auto` (half terminal lines), `all`, `none`, or a positive integer. |
| `MaxDirhist` | _100_ | Maximum number of visited directories to remember. |
| `MaxHistory` | _1000_ | Maximum number of commands to remember. |
| `MaxLog` | _1000_ | Maximum number of logs to keep. |
| `MaxPrintSelfiles` | _0_ | See description for `PrintSelfiles` below. | 
| `mvCmd` | _0_ | Set the default command to move files. Available options are: `0` = `mv -i`, `1` = `mv`, `2` = `advmv -gi`, and `3` = `advmv -g`. Options 2 and 3 include a progress bar for the move command. |
| `MaxJumpTotalRank` | _100000_ | When the sum of all ranks in the jump database reaches `MaxJumpTotalRank`, all ranks will be reduced 10%, and those falling below `MinJumpRank` will be deleted (exception made of directories in workspaces, bookmarked and pinned directories). |
| `MaxPath` | _40_ | `MaxPath` is only used for the `/p` option of the prompt: the current working directory will be abbreviated to its basename (everything after last slash) whenever the current path is longer than `MaxPath`. | 
| `MinNameTruncate` | _20_ | Minimum length at which a filename can be truncated in long view mode. |
| `MinJumpRank` | _10_ | When a directory rank in the [jump database](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroo-frecency-algorithm) falls below `MinJumpRank`, it will be forgotten (exception made of directories in workspaces, bookmarked and pinned directories). If set to 0, directories are kept indefinitely. |
| `Opener` | _unset_ | Choose the file opener for opening files with their default associated application, for example, Ranger's [**rifle**(1)](https://manpages.org/rifle) or [**xdg-open**(1)](https://manpages.org/xdg-open). If unset, [Lira](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener), **clifm**'s built-in opener, is used instead. |
| `Pager` | _false_ | Enable `Mas`, the file list pager. Consult the [`pg` command]() for more information. |
| `PreviewMaxSize` | _unset_ | Do not preview files larger than this value. Supported size units: `K`, `M`, `G`, `T` (e.g. `100M`). Supported size range: 1K-2047G. Set to -1 (or empty) to disable this feature (no limit). |
| `PrintDirCmds` | _false_ |  Print the list of commands executed in the current directory (the list is reset after changing the directory). |
| `PrintSelfiles` | _false_ | If set to _true_, always print the list of selected files. Since this list could become quite extensive, you can limit the number of printed entries using the `MaxPrintSelfiles` option (`-1` = no limit, `0` = auto (never print more than half terminal height), or any custom value). |
| `PrioritySortChar` | _unset_ | (Since 1.23.3) Sort filenames starting with `PrioritySortChar` first. Leave empty to unset. Supported values: ASCII characters from SPACE to TILDE (do not quote the value). TIP: A common value for this option is underscore (`_`). |
| `PrivateWorkspaceSettings` | _false_ | If set to `true`, settings changed in the current workspace (only via the command line or keyboard shortcuts) are kept private to that workspace and made persistent (for the current session only), even when switching workspaces. See the [workspaces section](https://github.com/leo-arch/clifm/wiki/Specifics#workspace-settings) for more information. |
| `PropFields` | `xfpIms` | Customize fields displayed in long view. See the [File details](https://github.com/leo-arch/clifm/wiki/Common-Operations#longdetail-view-mode) section for more information. |
| `PropFieldsGap` | `1` | Single or double space between fields in long view. See [File details](https://github.com/leo-arch/clifm/wiki/Common-Operations#longdetail-view-mode) for more information. |
| `PTimeStyle` | `%Y-%m-%d %H:%M:%S.%N %z` | Same as `TimeStyle` (see below), but for the [`p`/`pp` command](https://github.com/leo-arch/clifm/wiki/Introduction#p-prop). Available styles: **default**, **iso**, **long-iso**, **full-iso**, **full-iso-nano**, and **+FORMAT** (FORMAT is interpreted like in **strftime**(3)). Nano-second precision is available via the `%N` modifier. |
| `PurgeJumpDB` | _false_ | If set to _true_, remove non-existent directories from the jump database at startup. Note that this will remove paths pointing to unmounted filesystems (like removable devices or remote locations) which you still might want to keep for later access. Non-existent directories, however, will be eventually removed anyway due to their low rank value (see the [frecency algorithm](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroos-frecency-algorithm)). |
| `QuotingStyle` | _backslash_ | How to quote expanded ELNs (regular files only). Available options: `backslash`, `single`, and `double` (quotes). |
| `ReadAutocmdFiles` | _false_ | Read and run [autocommand files](https://github.com/leo-arch/clifm/wiki/Specifics#autocommand-files-cfmin-and-cfmout). |
| `Readonly` | _false_ | Run in [read-only mode](https://github.com/leo-arch/clifm/wiki/Specifics#read-only-mode). |
| `RestoreLastPath` | _false_ | If set to _true_, start **clifm** in the last visited directory (and in the last used workspace). This option is overridden by `StartingPath`. |
| `RlEditMode` | _1_ | Set readline editing mode: `0` for `vi` and `1` for `emacs`. |
| `rmForce` | _false_ | If set to _true_, do not ask for confirmation when removing files (`r` command only): **rm**(1) is invoked with the `-f` flag. |
| `SafeFilenames` | _true_ | Warn about [unsafe filenames](https://github.com/leo-arch/clifm/wiki/Introduction#safe-filenames) when creating/renaming files (`n` and `m` commands respectively). Since version 1.24.5. |
| `SearchStrategy` | _2_ | **Clifm** provides three search strategies: `0` = glob-only, `1` = regex-only, and `2` = glob-regex. This applies to the [quick search function](https://github.com/leo-arch/clifm/wiki/Introduction#pattern). |
| `ShareSelbox` | _false_ | Should the Selection Box be shared among different profiles? |
| `ShowHiddenFiles` | _false_ | Show hidden files (filenames starting with a dot). Supported values: `true`, `false`, `first`, `last`. |
| `SkipNonAlnumPrefix` | _true_ | When sorting files (either by `version` or `name`) skip non-alphanumeric characters. For example, `__gfile` is sorted as `gfile`, and thereby after `ffile`. This also impacts on hidden files: if set to false, `.hidden` will be listed before `afile`; otherwise, after `gfile`. |
| `SortDirs` | _first_ | Specify how to sort directories. Supported values: `first` (before files), `last` (after files), `asfiles` (no distinction is made between dirs and non-dir files). Note: This option is available since 1.28.10 (for previous versions, the boolean option `ListDirsFirst` was available). |
| `Sort` | _version_ | Choose the [sort method](https://github.com/leo-arch/clifm/wiki/Introduction#st-sort). |
| `SortReverse` | _false_ | Sort in reverse order (you can also use the `--sort-reverse` command-line option or the [`st` command](https://github.com/leo-arch/clifm/wiki/Introduction#st-sort)). |
| `SplashScreen` | _false_ | Print **clifm**'s logo screen at startup. |
| `StartingPath` | Current working directory | Specify **clifm**'s starting path. This option overrides `RestoreLastPath`. |
| `Suggestions` | _true_ | Enable [auto-suggestions](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions). |
| `SuggestCmdDesc` | _true_ | Suggest a brief description for internal commands (since version 1.9.2). |
| `SuggestFiletypeColor` | _false_ | It set to true, suggest filenames using the corresponding file type color (as specified in the color scheme file) instead of the default one (defined by the `sf` code in the color scheme file). See the [suggestions](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions) page. |
| `SuggestionStrategy` | _ehfj-ac_ | A list of checks to be performed when looking for possible suggestions. See the [suggestions](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions) page. |
| `SyntaxHighlighting` | _true_ | Enable/disable [syntax highlighting](#syntax-highlighting). | 
| `TabCompletionMode` | _unset_ | The method used to display possible completions. Supported values: `standard`, `fzf`, `fnf`, and `smenu`. If unset, it defaults to `fzf`, `fnf`, or `smenu` (in this order), and, if the corresponding binary is not found in **PATH**, it falls back to `standard`. Consult the [Tab completion section](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion). |
| `TerminalCmd` | _'xterm -e'_ | Only used when opening a directory via a new **clifm** instance (with the [`x` command](https://github.com/leo-arch/clifm/wiki/Introduction#x-x)), this option specifies the command to be used to launch a terminal emulator to run **clifm** on it. |
| `TermTitle` | _auto_ | (Since 1.27.4) Set terminal window title. Supported values: `auto` (if support is detected), `true` (always), and `false` (never). | 
| `TimeFollowsSort` | _true_ | If sorting files by time, use the same time files are sorted by for the time field in long view (disregarding the value set in `PropFields`). |
| `TimestampMark` | _false_ | Append an `a`, `b`, `c`, or `m` to timestamps (long view only) to indicate the kind of timestamp, i.e.  access, birth, status change, or modification time respectively. If using relative times, uppercase letters are used instead. |
| `TimeStyle` | `%b %e %H:%M` for recent files (< 6 months), or `%b %e  %Y` | Style used to print times/dates in long view mode. See [Time styles](https://github.com/leo-arch/clifm/wiki/Common-Operations#time-styles) for more information. |
| `Tips` | _true_ | Print a usage tip at startup. |
| `TotalSize` | _false_ | Display recursive directory sizes (long view only). Note: Before 1.28.11, this option was named `FullDirSize`. |
| `TrashAsRm` | _false_ | If set to _true_, the [`r` command](https://github.com/leo-arch/clifm/wiki/Introduction#c-l-e-edit-m-md-r) executes `trash` (see the [Trashing files page](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files)) instead of the `rm` shell command to prevent accidental deletions. |
| `TrashForce` | _false_ | If set to _true_, do not ask for confirmation when trashing files. |
| `TruncateNames` | _true_ | Truncate filenames longer than `MaxFilenameLen`. |
| `Umask` | Value inherited from the shell | Set the file mode creation mask (`077` is recommended). This option is ignored in [secure mode](https://github.com/leo-arch/clifm/wiki/Specifics#security). |
| `WelcomeMessage` | _true_ | Print a welcome message at program startup. |
| `WelcomeMessageStr` | _unset_ | Set a custom welcome message, for example, some inspirational phrase like `"Do not forget to feed the dogs!"`. Colors are available via escape codes. E.g.: `"\e[34mThey're hungry!\e[0m"`. An ending new line character will be appended automatically. |
| `WorkspaceNames` | _unset_ | A comma separated list of workspace names in the form `NUM=NAME`. Example: `"1=Main,2=Extra,3=GIT"`. If unset, workspaces are unnamed. |

**<sup>1</sup>** List of file type indicators:
| Indicator | File type |
| --- | --- |
| `/` | Directory |
| `@` | Symbolic link |
| `=` | Socket |
| `\|` | FIFO/pipe |
| `*` | Executable file |
| `+` | Block device |
| `-` | Character device |
| `?` | Unknown file type |

#### PROFILE FILE

The profile file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/profile.clifm`.  In this file you can add those commands you want to be executed at startup, even before listing files, for example, to display some ascii art, which can be done as follows:

1. Install [arttime](https://github.com/reportaman/arttime):

```sh
mkdir build && cd build
git clone https://github.com/reportaman/arttime
cd arttime
./install.sh
```

2. Add this line to the profile file:

```sh
~/.local/bin/artprint -t "Welcome to Clifm" -a $(ls ~/.local/share/arttime/textart | shuf | sed -n 1p); read -r
```

This will print a random ascii art (taken from the `arttime` gallery) followed by a "Welcome to Clifm" message.

Or, maybe you want to make cow say a few smart lines:

```sh
fortune | cowsay; read -r
```

#### Custom variables

You can also permanently set here some custom variables (enable the use of internal variables using the `--int-vars` command-line switch). For instance:

```sh
dir="/path/to/dir"
```
This variable may be used as a shortcut to the specified directory, for instance: `cd $dir`.

Custom variables could also be temporarily defined via the command prompt:

```sh
user@hostname ~ $ var="This is a test"
```

These temporary variables, unlike those defined in the profile file, will be removed at program exit.

#### PROMPTS FILE

This file contains prompts defintions and is found in `DATADIR/clifm/prompts.clifm`. It is automatically copied as `$XDG_CONFIG_HOME/clifm/prompts.clifm`. See the [prompt section](https://github.com/leo-arch/clifm/wiki/Customization#the-prompt) for more information.

#### KEYBINDINGS FILE

The keybindings file is `$XDG_CONFIG_HOME/clifm/keybindings.clifm`. It will be copied from `DATADIR/clifm` (usually `/usr/local/share/clifm`), and if not found, it will be created anew with default values. This file is used to specify the keyboard shortcuts used for some _ClifM_'s functions. The format for each keybinding is always `keyseq:function`, where `keyseq` is an escape sequence in GNU emacs style. A more detailed explanation can be found in the keybindings file itself.

#### PLUGINS DIRECTORY

The directory used to store programs or scripts pointed to by actions (in other words, [plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins)) is `DATADIR/clifm/plugins`. To modify one of these plugins, copy the corresponding plugin to the local plugins directory (`$XDG_CONFIG_HOME/clifm/plugins`) and edit it to your liking. This local plugins directory takes precedence over the system-wide one.

#### COLORS DIRECTORY

This directory, `DATADIR/clifm/colors`, contains available [color schemes](https://github.com/leo-arch/clifm-colors) as files with a `.clifm` extension. Color schemes are automatically copied to the local directory (`$XDG_CONFIG_HOME/clifm/colors`) as soon as you ask to edit the current color scheme (via the `cs edit` command).

If designing or editing a color scheme, the default one (`default.clifm`) could be used as a guide. Color schemes found in the local directory takes precedence over those in the data directory.

#### ACTIONS FILE

The file used to define custom actions is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/actions.clifm`. It will be copied from `DATADIR/clifm`, and if not found, it will be created anew with default values.

#### MIMELIST FILE

The [mime list file](https://github.com/leo-arch/clifm/blob/master/misc/mimelist.clifm) is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/mimelist.clifm`. It will be copied from `DATADIR/clifm`. This file, used by [Lira](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener), is just a list of file types and file names/extensions and their associated opening applications.

#### PREVIEW FILE

The [preview file](https://github.com/leo-arch/clifm/blob/master/misc/preview.clifm) is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/preview.clifm`. It will be copied from `DATADIR/clifm`. This file is [shotgun](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun) configuration file and makes use of the same syntax used by `Lira` in the `mimelist.clifm` file.

#### BOOKMARKS FILE

The bookmarks file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/bookmarks.clifm`. It is a list of user's bookmarks used by the [bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks) function.

#### HISTORY FILE

The history file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/history.clifm`.  A list of commands entered by the user and used by the [history](https://github.com/leo-arch/clifm/wiki/Introduction#history) function.

#### COMMAND LOGS FILE

The command logs file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/cmdlogs.clifm`. Command logs keep track of commands entered  in the command line. These logs have this form: `[date] current_working_directory:command`. For more information about logs see the [`log` command](https://github.com/leo-arch/clifm/wiki/Introduction/#log).

#### MESSAGE LOGS FILE

The message logs file is `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/msglogs.clifm`. Message logs are a record of errors and warnings and have the following form: `[date] message`. For more information about logs see the [`log` command](https://github.com/leo-arch/clifm/wiki/Introduction/#log).

#### KANGAROO'S DATABASE

The [directory jumper database](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroo-frecency-algorithm) is stored in `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/jump.clifm`.

---

## Kangaroo's _Frecency_ Algorithm

### The database

`Kangaroo`, the directory jumper (invoked via the [`j` command](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-je)), is designed to learn the navigation habits of the user. The information is stored in a database (`~/.config/clifm/profiles/PROFILE/jump.clifm`) used to get the best match for a given string provided by the user. In this sense, `Kangaroo` is like a quick, smart, and evolved cd function.

The information stored in the database, always per directory, is:

**a)** `Permanent entry` (`+`): this directory will not be deleted no matter its rank (since version `1.17`)
**b)** `Number of visits` \
**c)** `Date of first visit` (seconds since the Unix epoch) \
**d)** `Date of the last visit` \
**e)** `The absolute path to each visited directory`

With this information it is possible to build a ranking of directories to offer the user the most accurate matches for each query string. The matching algorithm takes into account mainly two factors: frequency and recency - which is why this kind of algorithm is often called a `frecency` algorithm (see the note 2 below).

After getting an initial list of matches based on the query string(s) entered by the user, the frecency algorithm is applied on each entry in the list. The algorithm is quite simple: `(visits * VISIT-CREDIT) / days-since-first-visit`. As a result, we get the average of visits per day since the day of the first visit (what we call the directory rank).

**Note**: VISIT-CREDIT is hardcoded to 200.

### Credits

There are however some further steps in the ranking process: **Bonus points**.

Extra credits or penalties are assigned based on the directories last access time according to the following algorithms:

| Lapse | Algorithm |
| --- | --- |
| Within last hour | `rank * 4` |
| Within last day | `rank * 2` |
| Within last week | `rank / 2` |
| More than a week |  `rank / 4` |

If the last query string matches the basename of a directory, the entry for this directory gets 300 extra credits. This is done simply because users normally use directory basenames as query strings: they are easier to remember.

In the same way, pinned directories get 1000 extra credits, bookmarked directories 500 credits, directories currently in a workspace 300 credits, and directories marked as permanent 300 credits.

For example: if the query string is `test`, `/media/data/test` will be matched. Now, if this directory was accessed within the last hour, and its rank was `200`, it becomes `800`. But, because the search string matches its basename, it gets `300` extra credits, and, if this directory is in addition bookmarked, pinned, and marked as permanent, it gets `1800` extra credits. In this way the total rank of this directory in the matching process is `2900`. In doing so, we have more chances of matching what the user actually wanted to match.

Once all entries in the initial list of matches have been filtered via the above procedure and ranked, we can return the best ranked entry. The higher rank a directory has, the more priority it has over the remaining entries in the initial list of matches.

### Shrinking the database

Automatic maintenance is done on the database as follows:

**a)** If `PurgeJumpDB` is set to `true` (see the [main configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file)), each entry in the database is checked at startup to remove non-existent directories. This option is set to `false` by default to avoid removing paths pointing to unmounted filesystems (like removable devices and remote locations) which you still might want to keep for later access. Non-existing directories, however, will be automatically removed anyway due to their low rank value (see point `b` below).

**b)** Once the sum total of ranks reaches `MaxJumpTotalRank` (by default `100000`), each individual rank is divided by a dynamic factor so that the total rank becomes less than or equal to `MaxJumpTotalRank`.

Whenever a directory rank falls below `MinJumpRank` (by default `10`), it is forgotten (removed from the database). If set to `0`, however, directories will never be forgotten.

Both `MinJumpRank` and `MaxJumpTotalRank` can be modified in the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file). The higher the value of `MaxJumpTotalRank`, the more time directories will be kept in the database. By contrast, the higher the value of `MinJumpRank`, the quicker directories will be removed from the database.

**Note**: Directories visited in the last 24 hours, just as bookmarked/pinned directories, and current directories in one or more workspaces, will not be removed from the database, no matter what their rank is. This is why the total rank could be higher than `MaxJumpTotalRank` and nonetheless no entry in the database gets deleted. If you want a directory to be indefinitely kept in the database, bookmark it or mark it as permanent (see [Excluding and keeping directories](https://github.com/leo-arch/clifm/wiki/Introduction#excluding-and-keeping-directories)).

**Note 2**: The idea of `frecency` was, as far as I know, first devised and designed by Mozilla. See https://wiki.mozilla.org/User:Mconnor/Past/PlacesFrecency. However, it is also implemented, though using different algorithms, by different projects like [autojump](https://github.com/wting/autojump), [z.lua](https://github.com/skywind3000/z.lua), [zoxide](https://github.com/ajeetdsouza/zoxide), and [fasd](https://github.com/clvv/fasd). Recently, since version 0.1.5, [lsx](https://github.com/souvikinator/lsx) has also implemented a frecency algorithm. 

---

## File opener

As **clifm**'s builtin file opener, `Lira` takes care of opening files when no opening application has been specified in the command line (or when used as a [standalone file opener](#6-using-clifm-as-a-standalone-file-opener)). It does this by automatically parsing a [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/mimelist.clifm): it first looks here for a matching pattern (either a MIME type or a filename), then checks for the existence of the command associated with this pattern, and finally executes it.

The configuration file used by Lira is by default `~/.config/clifm/profiles/PROFILE/mimelist.clifm` (where PROFILE is the name of your current profile). To set a different configuration file use the `--mimelist-file` command-line switch.

`Lira` is controlled via the [`mime` command](https://github.com/leo-arch/clifm/wiki/Introduction/#mm-mime-info-elnfilename-edit-import). File associations are stored in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/mimelist.clifm) and can be edited via the `mm edit` command (<kbd>F6</kbd> is also available).

When running for the first time, or whenever the configuration file cannot be found, **clifm** will attempt to copy the file from the **DATADIR** system directory, usually `/usr/share/clifm/mimelist.clifm` (if the file cannot be found here, it will be created anew with default values). 

`Lira` will check this file line by line, and if a matching line is found, and if at least one of the specified applications exists, this application will be used to open the corresponding associated file. Else, the next line will be checked. In other words, the precedence order is top to bottom (for lines) and left to right (for applications).

**NOTE**: In case of directories (whose MIME type is `inode/directory`), the entry will be used _only_ for the [open-with command](https://github.com/leo-arch/clifm/wiki/Introduction#ow).

### A note about MIME types

File MIME types are determined using 4 different sources, in this precedence order:

1. The `mime.types` file (available since 1.23.6)
2. `Moira` (since 1.27.15)
3. `Libmagic`
4. `Shared MIME-info` database (since 1.27.2)

The first step returning a valid MIME type is used.

1. The `mime.types` file is used to map file extensions to MIME types using a specific file: `~/config/clifm/mime.types`, `~/.mime.types`, or any other file set via the **CLIFM_MIMETYPES_FILE** environment variable (e.g., `CLIFM_MIMETYPES_FILE=/etc/mime.types clifm`). If none of these files is found, this step is skipped.<sup>1</sup>
Since version 1.27.3, Shared MIME-info XML files are supported as well: e.g., `CLIFM_MIMETYPES_FILE=/usr/share/mime/packages/freedesktop.org.xml clifm`.<sup>2</sup>
In case of issues, bear in mind that the `mime.types` file is read top to bottom, and that, in case of conflicts (mostly duplicate extensions), only the last entry is effective.

2. [`Moira`](https://github.com/leo-arch/clifm/wiki/FastMagic), or simply fast-magic, is **clifm**'s built-in file-type detection function. It is enabled by default, but can be disabled by setting `FastMagic` to `false` in the main configuration file. However, note that, when `Moira` is unable to identify a file, it falls back to `libmagic` anyway, so that it is recommended to keep this feature enabled.

3. `Libmagic` is the same library used by the [**file**(1)](https://manned.org/file.1) tool. It will fall back to the Shared MIME-info database when the returned MIME type is application/octet-stream (a more or less generic name used for unknown types).

4. The `Shared MIME-info` database is consulted via either [**mimetype**(1)](https://linux.die.net/man/1/mimetype) or [**xdg-mime**(1)](https://linux.die.net/man/1/xdg-mime), in this precedence order. More specifically, the commands used are: `mimetype -b` and `xdg-mime query filetype`. If none of these tools is found, this step is skipped.

<sup>1</sup> For more information about this file consult https://en.wikipedia.org/wiki/Media_type#mime.types.

<sup>2</sup> For more information about this file consult https://www.freedesktop.org/wiki/Specifications/shared-mime-info-spec/

**A use case for the _mime.types_ file:**

`Libmagic` knows nothing about [ILBM image files](https://en.wikipedia.org/wiki/ILBM), and returns `application/zip` for [OpenRaster images](https://en.wikipedia.org/wiki/OpenRaster). Create `~/.config/clifm/mime.types` with the following content:
```
image/x-ilbm      iff lbm
image/openraster  ora
```
Restart **clifm** and these MIME types will be immediately associated to all files having the specified extensions.<sup>3</sup> To test it, run `mm info` on any of these files.<sup>4</sup> An example file can be found [here](https://github.com/leo-arch/clifm/blob/master/misc/mime.types).

If required, edit the [mimelist](https://github.com/leo-arch/clifm/blob/master/misc/mimelist.clifm) and the [preview](https://github.com/leo-arch/clifm/blob/master/misc/preview.clifm) files (`mm edit` and `view edit`, to specify how files are opened and previewed respectively), and add a new line handling the corresponding MIME types (say, `image/x-ilbm=APP` and `image/openraster=APP`).

Take a look at [this issue in Ranger](https://github.com/ranger/ranger/issues/1804) for another concrete example.

> [!NOTE]
> Although sometimes convenient, determining file types by means of filename extensions alone is unreliable: a file, no matter its type, can bear any file extension, without restriction. Because of this, you might end up executing a command that was not intended due to wrong file identification. Be extra careful when doing this.

### 1. Syntax

In its most basic form, each line in the MIME list file consists of:

**a)** A left value: this is just a regular expression indicating what we are trying to match (it can be a filename, a file extension, or a MIME type).

**b)** A right value: a semicolon separated list of commands to be used as the opening application (the first existing program found in this list will be used).

For example:

```
^text/.*=leafpad
```

which is to be read as follows: Open text files (in this case we are partially matching a MIME type) using `leafpad`.

As explained below, this basic rule can be modified to get much more control on **what** we are matching and **how** we execute the opening application.

The syntax is this:

```sh
[!][X:][N:]REGEX=CMD [ARGS] [%[f,x]] [![E,O]] [&]; ...
```

Note that this syntax departs from the _Freedesktop_ specification in that we do not rely on desktop files (mostly used by desktop environments), but rather on **commands and parameters**.

### 2. The left value (REGEX)

#### 2.1. The `X` prefix

Without any prefixes the rule will attempt to match MIME types, disregarding if we are running on a graphical or non-graphical environment. For example,

```
^text/.*=leafpad
```

instructs **clifm** to open all text files using `leafpad`, no matter if we are running on a graphical or non-graphical environment.

However, we usually don't want to use `leafpad` if we're not running on a graphical environment. In this case, we can write a double rule as follows:

```
X:^text/.*=leafpad
!X:^text/.*=nano
```

where the first rule (via the `X` prefix) is intended for use on graphical environments, where we can use `leafpad`, and the second one (via the `!X` prefix) for non-graphical environments, where we rather prefer to use `nano`.

#### 2.2. The `N` prefix

Sometimes MIME types are not enough to identify a file, or we just want to match a specific filename. In this case, we can use the `N` prefix to tell **clifm** that we want to match a filename instead of a MIME type. For example:

```
X:N:^filename.txt$=leafpad
```

in which case we want to match exactly the filename `filename.txt` (no matter its MIME type).

If we want to match **file extensions**, instead of entire filenames, we can use a regular expression, as follows:

```
X:N:.*\.txt$=leafpad
```

Here, we are not matching a specific filename, but a specific file extension, so that the rule reads as follows: open all files ending with `.txt` using `leafpad`.

### 3. The right value (CMD)

The right value is a semicolon separated list of commands, each of which contains a command, and optionally, command arguments and modifiers. For example:

```
X:N:.*\.txt$=leafpad --sync,geany,mousepad,nano
```
which means: Open `.txt` files (graphical environments only) using `leafpad --sync`, or, if not found, `geany`, `mousepad`, or `nano`, in this order. The file to be opened will be appended to the command string, say `leafpad --sync FILE`.

#### 3.1. Placeholders

Use the **%f** placeholder to specify the position of the file to be opened in the command, for example:
```sh
mpv %f --terminal=no
```

will be translated into: `mpv FILE --terminal=no`

(since 1.22.13) The **%u** placeholder is expanded to the **file URI** for the original filename. For example, if the filename is `/home/user/this is a test file.txt`,

```sh
cmd %u
```

will be expanded to `cmd file:///home/user/this%20is%20a%20test%20file.txt`

If neither **%f** nor **%u** are specified, the file to be opened will be appended to the command string. Thus, this: `mpv --terminal=no` amounts to this: `mpv --terminal=no FILE`

(since 1.23.2) The **%m** placeholder is expanded to the file's MIME type.

#### 3.2. STDERR and STDOUT

Sometimes we might need to silence either standard error (STDERR), standard output (STDOUT), or both. Use `!E` and `!O` to silence them respectively. Both could be used together: `!EO`. Example: `leafpad %f !EO`, or, to silence _only_ STDERR: `leafpad %f !E`.

#### 3.3. Running in the background

The ampersand character (`&`) can be used, as usual, to run the opening application in the background. Example: `leafpad %f &`.

#### 3.4. The `%x` flag

The `%x` flag is a shorthand for `%f !EO &`: the command will be executed in the background and both STDOUT and STDERR will be silenced. As a plus, the command is executed in a new session (i.e. detached from the running terminal - via **setsid**(3)). This flag is recommended to open files via graphical applications.

**Note**: For Ranger users, this flag is equivalent to `flag f` in `rifle.conf`.

A few examples:

* For GUI applications:
```sh
APP %x
```

* For terminal applications:

```sh
TERM -e APP %x
```

Replace `TERM` and `APP` by the appropriate values (say, `xterm` and `vi` respectively). The `-e` option might vary depending on the terminal emulator used.

**Note**: In case of archives, the built-in [`ad` command](https://github.com/leo-arch/clifm/wiki/Introduction#ac-ad) could be used as opening application.

#### 3.5. Environment variables

Environment variables (e.g. `$EDITOR`, `$VISUAL`, `$BROWSER`, and even `$PAGER`) are also recognized by `Lira`. You can even set custom environment variables to be used exclusively by **clifm**. For example, you can set `CLIFM_TERM`, `CLIFM_EDITOR`, and `CLIFM_PDF`, and then use them to define some associations:

```sh
X:text/plain=$CLIFM_TERM -e $CLIFM_EDITOR %f &
X:N:.*\.pdf$=$CLIFM_PDF %f &
```

#### 3.6. Using shell scripts

Bear in mind that commands will be executed directly without shell intervention, so that no shell goodies (like pipes, conditions, loops, etc) are available. In case you need something more complex than a single command (including shell capabilities) write your own script and place the path to the script in place of the command. For example:

```sh
X:^text/.*:~/scripts/my_cool_script.sh
```

### 4. Some use cases

| Rule | Description |
| --- | --- |
| `^video/.*=mpv %f !E` | Open video files with `mpv` in the foreground and silence STDERR (this rule applies to both GUI and non-GUI environments) |
| `^video/.*=gmplayer %f !EO &` (or `gmplayer %x`) | Open video files with `gmplayer` in the background and silence both STDERR and STDOUT (this rule applies to both GUI and non-GUI environments) |
| `X:N:^some_filename$=leafpad %x;mousepad %x;kate %x;gedit %x` | Match a filename exactly<sup>1</sup> (GUI only) |
| `X:N:^str.*=leafpad %x;mousepad %x;kate %x;gedit %x` | Match a filename partially (all filenames starting with `str`) |
| `N:.*\.txt$=nano;vim;vi;emacs` | Match a single file extension (this rule applies to both GUI and non-GUI environments) |
| `X:N:.*\.(sh\|c\|py\|pl)$=geany %x;leafpad %x;nano` | Match multiple file extensions |
| `!X:^audio/mp3$=mpv %f --terminal=no` | Match a single MIME type (non-GUI only) |
| `X:^audio/.*=vlc %x;gmplayer %x;mplayer;mplayer2` | Match multiple MIME types, in this case any file whose main type is `audio`<sup>2</sup> |

<sup>1</sup> If the filename contains a dot, quote it like this: `some_file\.ext` to prevent the REGEX parser from interpreting it.

<sup>2</sup> In case of MIME types, you can also write the entire expression without relying on any regular expression. For example: 
`!X:text/plain=$TERM -e $EDITOR %f &;$VISUAL;nano;vi`

For more information take a look at the [mimelist file](https://github.com/leo-arch/clifm/wiki/Specifics#mimelist-file) itself. Access this file by pressing <kbd>F6</kbd> or entering `mm edit`.

### 5. Using a third-party opener

This can be done in two ways:

a. Set `Opener` in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc) to the name of the desired opener. For example, to use Ranger's [**rifle**(1)](https://manpages.org/rifle):

```sh
Opener=rifle
```
or, if you prefer [**xdg-open**(1)](https://manpages.org/xdg-open):

```sh
Opener=xdg-open
```

b. Tell `Lira` to open all files, no matter the MIME type or filename, via the desired opener. For example:

```sh
.*=rifle
```

### 6. Using _clifm_ as a standalone file opener

Even though **clifm** is a file manager, it can be used as a standalone file opener as well via the `--open` command-line option. For example:

```sh
clifm --open /path/to/my_file.jpg
clifm --open /path/to/my_dir
clifm --open https://some_domain
```

**Note**: When opening web resources **clifm** will query the mimelist file using `text/html` as MIME type. Whatever association it finds for this specific MIME type will be used to open the web resource.

---

## Expansions, completions, and suggestions

### Tab completion

**Clifm** provides two main tab completion modes: `standard` and `fzf` (though `fnf` and `smenu` are also supported. See below)

**Standard mode**

![stdtabcomp](https://i.postimg.cc/c4R2vncC/std-tabcomp.png)

**FZF mode**

![fzftabcomp](https://i.postimg.cc/hv9yQkT6/fzf-tabcomp.png)

By default, **clifm** uses the `fzf`, `fnf`, or `smenu` mode (in this order) if the corresponding binary is found in **PATH**.<sup>1</sup> Otherwise, the standard mode (readline's built-in) is used. To force the use of a specific mode run **clifm** with `--stdtab`, `--fzftab`, `--fnftab`, or `--smenutab`<sup>2</sup> (or set `TabCompletionMode` to the appropriate value in the configuration file).

<sup>1</sup> You can get `fzf` from the [git repository](https://github.com/junegunn/fzf) or install it via your distribution's package manager.\
<sup>2</sup> Since 1.26.1, these options are deprecated. Use `--tabmode=(fnf|fzf|smenu|standard)` instead.

---

Tab completion is available for the following commands/cases:

| | Observation | Multi-selection (fzf/fnf mode) | File previews (fzf mode)<sup>3</sup> |
| --- | --- | --- | --- |
| Command names | Both internal commands (**clifm** specific) and program names in `PATH` | :x: | :x: |
| Command parameters | Both internal and command names in `PATH`. Nested parameters, just as parameters not starting with a dash, are not supported | :x: | :x: |
| Environment variables | Example: `$t` ➔ <kbd>TAB</kbd> ➔ `$TERM` | :x: | :x: |
| Users home directory | Example: `~r` ➔ <kbd>TAB</kbd> ➔ `~root/` | :x: | :x: |
| Paths | | :heavy_check_mark: <sup>1</sup> <sup>2</sup> | :heavy_check_mark: |
| Search patterns history | Example: `/*` ➔ <kbd>TAB</kbd> | :x: | :x: |
| Search patterns (quick search) | Example: `/*.pdf` ➔ <kbd>TAB</kbd> | :heavy_check_mark: | :heavy_check_mark: |
| Wildcards | Example: `s *.[ch]` ➔ <kbd>TAB</kbd> ➔ All files ending with `.c` and `.h` will be listed. Only glob expressions in the _last path component_ will be expanded | :heavy_check_mark: | :heavy_check_mark: |
| File types | Example: `=x` ➔ <kbd>TAB</kbd> ➔ List all executable files in the current directory. See the [files filter](https://github.com/leo-arch/clifm/wiki/Introduction/#filter-files-with-the-tab-key) section for more information | :heavy_check_mark: | :heavy_check_mark: |
| ELNs | Example: `s 12` ➔ <kbd>TAB</kbd> ➔ `s filename` (or, if 12 refers to a directory, `s dir/`). See the [ELNs section](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns) | :x: | :x: |
| ELN ranges | See the [ELNs section](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns) | :heavy_check_mark: <sup>1</sup> | :heavy_check_mark: |
| `sel` keyword | See [the sel keyword](#the-sel-keyword) | :heavy_check_mark: <sup>1</sup> | :heavy_check_mark: |
| Deselection | Via the [`ds, desel` command](https://github.com/leo-arch/clifm/wiki/Introduction#ds-desel) (only for second word or more) | :heavy_check_mark: <sup>1</sup> | :heavy_check_mark: |
| Bookmark paths | Via the [`b:NAME` construct](https://github.com/leo-arch/clifm/wiki/Common-Operations#operating-on-specific-bookmarks) | :heavy_check_mark: | :heavy_check_mark: |
| Bookmark names | Via the [`bm` command and the `b:` construct](https://github.com/leo-arch/clifm/wiki/Introduction#bm-bookmarks). To make use of the bookmarks completion, make sure to specify some name for your bookmarks, since these names are used by the completion function | :x: | :x: |
| Workspaces | Via the [`ws` command](https://github.com/leo-arch/clifm/wiki/Introduction#ws) | :x: | :x: |
| File tags | Via the [`tag` command and the `t:` construct](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files) | :heavy_check_mark: <sup>1</sup> (only for the `t:TAG` construct and for tagged files when using the untag `tu` command) | :heavy_check_mark: (only for `t:TAG`) |
| Color schemes | Via the [`cs` command](https://github.com/leo-arch/clifm/wiki/Introduction#cs-colorschemes) | :x: | :x: |
| Profiles | Via the [`pf` command](https://github.com/leo-arch/clifm/wiki/Introduction#pf-profile) | :x: | :x: |
| Prompts | Via the [`prompt` command](https://github.com/leo-arch/clifm/wiki/Introduction#prompt) | :x: | :x: |
| Sort method | Via the [`st` command](https://github.com/leo-arch/clifm/wiki/Introduction#st-sort) | :x: | :x: |
| Open-with | Via the [`ow` command](https://github.com/leo-arch/clifm/wiki/Introduction#ow) | :x: | :x: |
| Directory history | Via the [`j` command](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-jo-je) | :x: | :x: |
| Commands history | Via the [`!` command](https://github.com/leo-arch/clifm/wiki/Introduction#history) | :x: | :x: |
| Aliases | Via the [`alias` command](https://github.com/leo-arch/clifm/wiki/Introduction#alias) | :x: | :x: | 
| Network resources | Via the [`net` command](https://github.com/leo-arch/clifm/wiki/Introduction#net) | :x: | :x: |
| Remove from trash | Via the [`trash del` command](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files) | :heavy_check_mark: <sup>1</sup> | :x: |
| Restore trashed files | Via the [`untrash` command](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files) | :heavy_check_mark: <sup>1</sup> | :x: |

<sup>1</sup> Press <kbd>TAB</kbd> to expand possible matches, then press <kbd>TAB</kbd> again over the desired entry to select it. Once desired entries are selected, press <kbd>Enter</kbd> or <kbd>Right</kbd>: selected entries will be inserted into the command line. The following keybindings are available:

  **Ctrl+s**: select all entries \
  **Ctrl+d**: deselect all entries \
  **Ctrl+t**: toggle selected entries

<sup>2</sup> Multi-selection, provided there is no slash in the query string, is available for the following commands: `ac`, `ad`, `bb`, `br`, `d`/`dup`, `p`/`pr`/`prop`, `r`, `s`, `t`/`tr`/`trash` , and `te`. 

<sup>3</sup> See the [file previews section](#tab-completion-with-file-previews) below for further information.

#### The FZF mode

If using  the `fzf` mode, the completions interface could be customized using the `FzfTabOptions` option in the color scheme file.<sup>1</sup> `--height`, `--margin`, `+i`/`-i`, `--query`, `--read0`, and `--ansi` will be appended to set up some details of the completions interface. Set this value to `none` to pass no option, to the empty string (`""`) to load the default values,<sup>2</sup> or to any other custom value. Unless set to `none`, any option specified here will override **FZF_DEFAULT_OPTS**.

If set neither in `FzfTabOptions` nor in **FZF_DEFAULT_OPTS** (in this order), the height of the FZF window is set to the default value: 40% of the current terminal number of lines/rows.

To use `fzf` global settings (defined in **FZF_DEFAULT_OPTS**), set `FzfTabOptions` to `none`.

**NOTE**: For compatibility reasons, **clifm** uses by default a simple 16 colors theme. For some nicer, more modern color schemes visit https://github.com/junegunn/fzf/wiki/Color-schemes.

<sup>1</sup> FZF options, just as the prompt and the warning prompt strings, might be defined in the configuration file as well to keep backwards compatibility. However, this will be removed in a future release.

<sup>2</sup> Default values for this option are: `--color=16,prompt:6,fg+:-1,pointer:4,hl:5,hl+:5,gutter:-1,marker=2,border:7:dim --bind tab:accept,right:accept,left:abort,alt-p:toggle-preview,change:top,alt-up:preview-page-up,alt-down:preview-page-down --inline-info --layout=reverse-list --preview-window=wrap,border-left`.

#### Tab completion with file previews?

Yes, if running in [fzf mode](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion) file previews are available by default (disable this feature via the `--no-fzfpreview` command-line switch or setting  the`FzfPreview` option in the main configuration file to `false`). See the [shotgun section](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun) for more information.

Image previews are also available via the [`clifmimg` plugin](https://github.com/leo-arch/clifm/tree/master/misc/tools/imgprev#image-previews-via-ueberzug).

#### Troubleshooting fzf

* With default options, **clifm** should work without any hassle with _fzf_ version 0.27 (released April 6, 2021). As far as we know, the only option not supported by _fzf_ 0.18 (at least) is the `border-left` argument used in the `--preview-window` option. Removing this argument from `FzfTabOptions` should result in full 0.18 compatibility.

* The window borders (mostly the preview window) are drawn with weird characters: you might need to install a proper Unicode font. In case this is not possible, add `--no-unicode` to `FzfTabOptions` to run _fzf_ without Unicode support.

* Image previews are misplaced: Consult the [image previews section](https://github.com/leo-arch/clifm/blob/master/misc/tools/imgprev/README.md#troubleshooting).

#### No FZF? Try with FNF

If _fzf_ is not available for any reason, or if you just want to try a different fuzzy finder, **clifm** provides support for [_fnf_](https://github.com/leo-arch/fnf), a fork of _fzy_ (forked, hacked, and maintained by **clifm** devs themselves). The procedure is quite straightforward:

1. [Install fnf](https://github.com/leo-arch/fnf#installation)

2. Tell **clifm** to run with fnf
```sh
clifm --fnftab #since 1.26.1 the proper option is --tabmode=fnf
```

or set `TabCompletionMode` in the configuration file to `fnf`.

**Clifm** runs _fnf_ with the following options:
```sh
--read-null --pad=NUM --query="STR" --reverse --tab-accepts --right-accepts --left-aborts --lines=NUM
```

For more information consult **fnf**(1).

#### A different alternative: _smenu_

[smenu](https://github.com/p-gen/smenu) can also be used to display tab completion matches. Run **clifm** with the `--smenutab` switch, or set `TabCompletionMode` to `smenu` in the configuration file.

`smenu` is executed using the following parameters:
```sh
smenu -t -d -nNUM -P$'\n'
```

Use the `t` key to select multiple entries.

Type `/QUERY` to search for entries matching QUERY in the list of matches (a fuzzy search is performed by default, but can be customized via a configuration file). Consult **smenu**(1) for more information.

The `smenu` interface can be customized via the **CLIFM_SMENU_OPTIONS** environment variable. For example:

```sh
-a t:1,b b:3 c:r ct:2,r sf:5,r st:6,r mt:6,b
```

If this variable is unset, the following options are used instead:

```sh
-a t:2,b b:4 c:r ct:2,r sf:6,r st:5,r mt:5,b
```

#### Quoting system

**Clifm** uses a Bash-style quoting system, so that this filename: `this is a test@version{1}` is expanded as follows: `this\ is\ a\ test\@version\{1\}`

#### Case sensitivity

By default, path completion via the <kbd>TAB</kbd> key is performed ignoring case. To change this behavior, set `CaseSensPathComp` to `true` in the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file), or run **clifm** using the `--case-sens-path-comp` command-line option.

#### Fuzzy match

**Clifm** can perform fuzzy completion (just as suggestions) for filenames and paths. For example `dwn`<kbd>TAB</kbd> will be completed as `Downloads` and suggested as `dwn > Downloads`. To enable this feature use the `--fuzzy-match` command-line switch.

When fuzzy matching is enabled the matching process is as follows (where NEEDLE is the query string and HAYSTACK is the string to be compared to):

1. Regular matching: check whether the string HAYSTACK starts with or equals the string NEEDLE. E.g.: `doc` matches  "docs"
2. Check whether the string NEEDLE is contained in the string HAYSTACK (beginning, middle or end). E.g.: `doc` matches "mydocs"
3. Check whether each character in NEEDLE is contained in HAYSTACK (in the same order they appear in NEEDLE). E.g.: `doc` matches "nee<u>d</u>le-<u>o</u>n-<u>c</u>up". However, beggining of words is prefered, so that "<u>d</u>ay-<u>o</u>f-<u>c</u>alendar" will be prefered in this case over "needle-on-cup".

If any of the above steps (in this order) is true, we have a match.

Two fuzzy matching algorithms are available:

1. Version 1: Faster, but **not** Unicode aware.
2. Version 2: Slower, but Unicode aware.

Version 2 is used by default, though only if the query string contains at least one Unicode character. Otherwise, it falls back to version 1. To force the use of version 1, set `FuzzyAlgorithm` to `1` in the config file or run with `--fuzzy-algo=1` in the command line.

### The _sel_ keyword

**Clifm** will automatically expand the `sel` keyword: `sel` indeed amounts to `file1 file2 file3 ...`.

**Note**: Since version 1.9.9, `s:` can be used in place of `sel`, to be in line with `t:` (for [tags](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files)) and `b:` (for [bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks)). This avoids the conflict between [`sel` as command](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) and `sel` as keyword.

#### Usage examples

| Command | Description |
| --- | --- |
| `sel<TAB>` / `s:<TAB>` / `sb` | List currently selected files<sup>1</sup> |
| `p sel` | List file properties of _all_ selected files |
| `c sel` | Copy selected files to the current directory<sup>2</sup> |
| `chmod +x sel` | Set the executable bit on all selected files |

<sup>1</sup> `s:` works exactly as `sel`, except that it does not need to be preceded by a command. `sb` will open the deselection screen.

<sup>2</sup> If the destiny directory is omitted, selected files are copied/moved to the current working directory, that is to say, `c sel` amounts to `c sel .`. The same goes for the `m` command. If you want to copy or move several files to some specific directory, specify the desired directory: `c sel 12` or `m sel 12` (provided the ELN 12 corresponds to a directory).

---

### ELN ranges

ELNs and ELN ranges will be also automatically expanded, provided the corresponding ELNs actually exist, that is to say, provided some filename is listed on the screen under those numbers.

For example: `diff 1 118` will only expand `1`, but not `118`, if there is no ELN `118`.

In the same way, the range `1-118` will only be expanded provided there are 118 or more entries listed on the screen.

If this feature somehow conflicts with the command you want to run, say, `chmod 644 ...`, because the current number of files is equal or larger than 644 (in which case **clifm** will attempt to expand that number), then you can run the command as external: `;chmod 644...`

Of course, combinations of all these features is also possible. Example: `c sel file* 2 23-31` will copy all selected files, plus all files whose name starts with "file", plus those files corresponding to the ELNs `2`, and `23` to `31`, to the current working directory.

To make it easier to identify which files are contained in a range, tab completion for ranges is available, not to complete though, but to list the filenames comprised in a given range of ELNs.

---

### Auto-suggestions

`Gemini` is a built-in auto-suggestion system (similar to the one provided by the [Fish shell](https://fishshell.com/docs/2.3/index.html#autosuggestions)). As you type, `Gemini` will suggest already used commands, internal parameters (fixed and non-fixed parameters like profiles, color schemes, and remotes names), filenames, visited directories, bookmarks, aliases, and programs in your `PATH`.

<p align="center"><img src="https://i.postimg.cc/CK3sCvhg/autosuggestions2.png"></p>

The white text before the cursor is what is actually typed so far, while the text after the cursor (here printed in a dimmed magenta color), is the suggested text.

To accept the entire suggestion press <kbd>Right</kbd> or <kbd>Ctrl+f</kbd> (otherwise, keep typing and the suggestion will be ignored). The whole line will turn white (or whatever is the color you use for the text typed in the command line) and the cursor will be moved to the end of the line. Then you can press <kbd>Enter</kbd> as usual to execute the suggested command.

To accept the _first suggested word only_, press <kbd>Alt+Right</kbd> or <kbd>Alt+f</kbd>.

When looking for suggestions, `Gemini` will perform one or more of the following checks:

|  | Description | When |
| --- | --- | --- |
| 1 | **Clifm** commands and parameters (including the `sel` keyword)<sup>3</sup> | First word for commands and second or more for parameters |
| 2 | Entries in the commands history list (already used commands) | First word |
| 3 | Filenames in the current working directory | Always<sup>1</sup> <sup>4</sup> |
| 4 | Directories in the jump database (already visited directories) | Always<sup>1</sup> |
| 5 | Path completion | Always<sup>1</sup> <sup>4</sup> |
| 6 | Program names in `PATH`<sup>3</sup> | First word |
| 7 | Shell builtins<sup>2</sup>  <sup>3</sup> | First word |
| 8 | Aliases names | Always |
| 9 | Bookmark names | Always |
| 9 | ELNs | Always |
| 10 | Brief description for internal commands | First word<sup>5</sup> |

<sup>1</sup> Only provided `autocd` (for directories) and/or `auto-open` functions are enabled (default). Otherwise, the checks are made only for the second or more words.

<sup>2</sup> The shell name is taken from `/bin/sh`. The following shells are supported: bash, dash, fish, ksh, tcsh, and zsh.

<sup>3</sup> Command names are checked in the following order: **clifm** internal commands, command names in `PATH`, shell builtins.

<sup>4</sup> Fuzzy suggestions are supported. For example, `dwn > Downloads`. Enable this feature via the `--fuzzy-matching` command-line switch or setting `FuzzyMatching` to `true` in the configuration file. There are two fuzzy matching algorithms available: `1` (faster, but not Unicode aware), and `2` (slower, Unicode aware). You can set this option via the `--fuzzy-algo` command-line switch or the `FuzzyAlgorithm` option in the configuration file. It defaults to `2`.

<sup>5</sup> You can disable this feature via the `SuggestCmdDesc` option in the configuration file (since version 1.9.2).

Bear in mind that suggestions for ELNs, aliases, bookmark names, the [jump function](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-jo-je), just as filenames and paths (if fuzzy-suggestions are enabled) do not work as the remaining suggestions: they do not suggest possible completions for the current input string, but rather the value pointed to by it. For example, in the following image, the string `4` is said to point to `.github` because the current list of files includes a file named `.github` whose ELN is `4`.

<p align="center"><img src="https://i.postimg.cc/nVYG7YNy/suggestion-bm3.png"></p>

When accepting the suggestion (by pressing <kbd>Right</kbd> or <kbd>Ctrl+f</kbd>), the string typed so far will be replaced by the corresponding suggestion.

#### Suggestion checks order

The order of these checks could be customized via the `SuggestionStrategy` option in the configuration file. Each check is assigned a lowercase letter:

| Letter | Check |
| --- | --- |
| `a` | Aliases names |
| `b` | Bookmark names |
| `c` | Path completion |
| `e` | ELNs |
| `f` | Files in the current directory |
| `h` | Commands history |
| `j` | The directory jumper database |
| `-` | Skip a check |

The value taken by `SuggestionStrategy` is a string of seven characters containing the above letters. The letters order in this string specifies the order in which the suggestion checks will be performed. For example, to perform all checks in the same order above, the value of the string should be `abcefhj`. Or, if you prefer to run the history check first: `habcefj`. Finally, you can ignore one or more checks using a dash (`-`). So, to ignore the bookmarks and aliases checks, set `SuggestionStrategy` to `h--cefj`. The default value for this option is `ehfjbac`.

**Note**: The check for program names in `PATH` is always executed at last, except when the `ExternalCommands` option (see also the `--no-ext` command-line option or the `ext` command) is disabled, in which case suggestions for them are simply skipped.

#### Suggestions color

The color of the suggested string could be customized in the [color schemes file](https://github.com/leo-arch/clifm/wiki/Customization#colors) using the appropriate codes:

| Code | Description | Default color |
| --- | --- | --- |
| `sb` | Shell builtins (_7 above_) | `02;33` (dimmed yellow) |
| `sc` | Aliases and commands suggestions (program names in `PATH`) (_6 above_) | `02;31` (dimmed red) |
| `sd` | Internal commands description | `02;37` (dimmed gray) |
| `sf` | Bookmarks, file and directory names suggestions (_3-5, and 8-9 above_) | `02;04;36` (dimmed underlined cyan)_<sup>1</sup>_ |
| `sh` | Command history suggestions (_2 above_) | `02;35` (dimmed magenta) |
| `sp` | Suggestions pointer: Greater-than sign (`>`) used when suggesting ELNs, bookmarks and aliases names | `02;31` (dimmed red) |
| `sx` | Suggestions for **clifm** internal commands and parameters (_1 above_) | `02;32` (dimmed green) |
| `sz` | Filenames (fuzzy) (_3-5 above_) | `02;04;35` (dimmed underlined magenta) |

_<sup>1</sup>_ You can set `SuggestFiletypeColor` to `true` in the configuration file to suggest filenames using the corresponding file type color instead of the generic one defined by the `sf` code. This applies to checks 3-5 and 8-9 above.

**NOTE**: Bear in mind that [the warning prompt](https://github.com/leo-arch/clifm/wiki/Customization#the-warning-prompt) depends on the suggestions system, so that it will not be available if this system is disabled.

#### Troubleshooting

#### Some suggestions are not visible

Try modifying the color for the corresponding suggestion type. It might be the case that your terminal is not able to print some specific color or attribute. See tyhe [Suggestions color](#suggestions-color) section above.

#### Some suggestions are never displayed

This might be due to the suggestions strategy order. For example, if an alias name is found in the commands history, its definition will simply not be suggested, because by default history entries are checked before alias names. See the [Suggestions check order](#suggestion-checks-order) above.

**Note**: The following fixes apply to versions 1.7 and below. For later versions the suggestions system should work out of the box.

##### a. FreeBSD

Suggestions will not work on the default FreeBSD console (`vt`, _aka_ `Newcons`), since it does not support `ECMA-48` status report commands, necessary to get the current cursor position to print suggestions. As a workaround, you can switch to the `sc` console (_aka_ `syscons`), which does support `ECMA-48` commands. Edit `/boot/loader.conf` and set `kern.vty` to `sc`:

```sh
kern.vty="sc"
```
You might need to reboot the computer for changes to take effect.

Now, set `CLIFM_FREEBSD_CONSOLE_SC` environment variable to `1` and run **clifm**:

```sh
export CLIFM_FREEBSD_CONSOLE_SC=1
clifm
```

However, there are two drawbacks with this workaround:
1) X will not work
2) <kbd>Alt</kbd> keybindings will not work either. To fix this issue consult the [Keybindings issues section](https://github.com/leo-arch/clifm/wiki/Introduction/#keybindings-issues).

##### b. NetBSD

For the time being, suggestions will not work for the default NetBSD console (`wsvt25`).

---

## Syntax highlighting

<p align="center"><img src="https://i.postimg.cc/dVzygLzR/highlight.png"></p>

**Clifm** provides syntax highlighting for the following cases:

| Element | Default color | Color code |
| --- | --- | --- |
| Brackets (`()[]{}`) | cyan (`00;36`) | `hb` |
| Expansion chars (`~*`) | cyan (`00;36`) | `he` |
| Comments (starting with `#`) | dimmed red (`02;31`) | `hc` |
| Numbers | magenta (`00;35`) | `hn` |
| Option parameters (starting with `-`) | cyan (`00;36`) | `hp` |
| Process separators (`;\|&`) | green (`00;32`) | `hs` |
| Quoted strings (`'` and `"`) | yellow (`00;33`) | `hq` |
| Slashes | cyan (`00;36`) | `hd` |
| Stream redirection (`>`) | red (`00;31`) | `hr` |
| Variable names (preceded by `$`) | green (`00;32`) | `hv` |

Highlighting colors could be customized editing the corresponding color code in the `InterfaceColors` section of the current color scheme file. For example, to get quoted strings highlighted in bold green:
```sh
... hq=01;32 ...
```

To edit the color scheme file press <kbd>F8</kbd> or enter `cs edit`.

To disable syntax highlighting you can either set `SyntaxHighlighting` to `false` in the configuration file (<kbd>F10</kbd>), or run **clifm** with the `--no-highlight` command-line option. 

---

## Actions

`Actions` are names given to specific plugins, so that we only need to run this "name" just as if it were any other command. So, supposing the action `ab` is linked to the plugin `ab.sh`, you only need to enter `ab` in order to execute `ab.sh`.

To list currently available plugins and associated action names, enter `actions`.

For more information about actions and plugins, see the [plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins) section.

---

## Autocommands

Heavily inspired by [vifm](https://vifm.info/vimdoc.shtml), the `autocommands` function allows the user a fine-grained control over **clifm** settings.

**Note**: We describe here _permanent_ autocommands, which need to be defined in the configuration file. _Temporary_ autocommands (set via the command line and valid only for the current directory and the current session) are also available via the [auto](https://github.com/leo-arch/clifm/wiki/Introduction#auto) command.

This function was mostly devised as a way to improve performance for remote filesystems (usually slower than local ones) by allowing you to turn off some features (like the files counter) that might greatly affect performance under some circumstances (like remote connections). However, the autocommands function is not restricted to this specific use case: use it for whatever purpose you find useful, for example, to display a kind welcome message for your documents directory, or some friendly reminder like "Do not touch!".

Add a line preceded by the `autocmd` keyword to the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file). The general syntax is:

```sh
autocmd TARGET cmd,cmd,cmd
```

`TARGET` specifies the object to which subsequent commands will apply. It can match either directory names (paths) or workspaces. 

1. To match directory names use a glob pattern (as specified by [**glob**(7)](https://www.man7.org/linux/man-pages/man7/glob.7.html)). If no glob metacharacter is provided, the string will be compared as is to the current working directory. To invert the meaning of a pattern, prepend an exclamation mark. To match all directories under a specific directory (including this directory itself) use the double asterisk (`**`). A few examples:

| Target | Description |
| --- | --- |
| `~/Downloads` | Match exactly the `Downloads` directory (and only this directory) in your home directory |
| `~/Downloads/*` | Recursivelly match all subdirectories in `~/Downloads` (**excluding** the `Downloads` directory itself) |
| `~/Downloads/**` | Recursively match all subdirectories in `~/Downloads` (**including** the `Downloads` directory itself) |
| `~/Downloads/*.d` | Match all subdirectories in `~/Downloads` ending with `.d` (**excluding** the `Downloads` directory itself) |
| `!~/Downloads` | Match everything **except** the `~/Downloads` directory |

2. `TARGET` is also able to match workspaces using the ampersand character (`@`) followed by the `ws` keyword and then the workspace number. For example, to match the third workspace: `@ws3`, and to match the first workspace: `@ws1`. To match all workspaces execpt the second one: `!@ws2`.

`TARGET` is followed by a comma separated list of commands:

* `!CMD`: The exclamation mark allows you to run shell commands, custom binaries or scripts 
* The following codes are used to control **clifm**'s file list:

| Code | Description | Example |
| --- | --- | -- |
| `cs` | Color scheme | `cs=nord` |
| `fc` | Files counter | `fc=0` |
| `ft` | Files filter | `ft=.*\.pdf$` |
| `fz` | Recursive directory size | `fz=1` |
| `hf`\|`hh` | Hidden files | `hf=0` |
| `lm` | Light mode | `lm=1` |
| `lv`\|`ll` | Long/detail view | `lv=1` |
| `mf` | Max files | `mf=100`<sup>1</sup> |
| `mn` | Max filename length | `mn=20`<sup>1</sup> |
| `od` | Only directories | `od=1` |
| `pg` | Pager | `pg=0` |
| `st` | Sort method | `st=size` |
| `sr` | Reverse sort | `sr=1` |

To remove a value, set the option to an empty value. For example, to remove the files filter and the color scheme : `ft=,cs=`.

<sup>1</sup> This option supports the `unset` keyword to remove the corresponding limit. For example, `mf=unset,mn=unset`.

#### Examples

```sh
#1. Run in light mode and disable the files counter for the remotes directory
autocmd /media/remotes/** lm=1,fc=0

#2. Just a friendly reminder
autcomd ~/important !printf "Important: keep your fingers outta here!\n" && read -n1

#3. This directory has thousands of files. Show only the first hundred and enable the pager
autocmd /usr/bin mf=100,pg=1

#4. Lots of media files (with large filenames). Truncate filenames to 20 chars max and run the files previewer
autocmd ~/media mn=20,!~/.config/clifm/plugins/fzfnav.sh

#5 .part files are annoying. Let's hide them from the Downloads directory
autocmd ~/Downloads/** ft=!.*\.part$

#6. I want the second workspace, no matter what the current directory is, to list files in long view:
autocmd @ws2 lv=1

#7. Mmm, just because I can. Be creative!
autocmd /home/user hf=0,lv=1,cs=gruvbox
autocmd / lv=1,fc=0,st=size,cs=solarized
```

The first example is the recommended configuration for directories containing remote filesystems.

As seen in the fourth example, plugins can be used here as well: in this case, we want to run `fzfnav` (to make use of the files preview capability) whenever we enter the `Downloads` directory, usually containing videos, music, and images.

**NOTE**: If you decide to use a plugin, bear in mind that it will not be able to communicate with **clifm**, because `autocommands` always executes commands as external applications using the system shell.

Bear in mind that _autocmd_ directives are evaluated from top to bottom, so that subsequent matching entries will overwrite options set previous entries.

#### Autocommand notifications

By default, a gray `A` is printed to the left of the prompt whenever an autocommand is active for the current directory.

The behavior of this indicator can be customized via the `InformAutocmd` option in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc).

The color used to colorize this indicator is `ac` (consult the [colors section](https://github.com/leo-arch/clifm/wiki/Customization#colors) for more details).

#### Autocommand files: `.cfm.in` and `.cfm.out`

**Note**: Since version `1.16.11`, this feature must be enabled first by setting `ReadAutocmdFiles` to `true` (defaults to false) in the [main configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc). Since version `1.17.7` this option is automatically set to `false` if running on an untrusted environment (i.e. if running with `--secure-cmds`, `--secure-env` or `--secure-env-full`).

Two files are specifically checked by the autocommands function: `.cfm.in` and `.cfm.out` (they must be non-empty regular files of at most **PATH_MAX** (usually 4096) bytes, and no NUL byte must be contained in them).

The content of these files is a _single_ instruction, either a shell command or, if you need more elaborated stuff, a script (or a custom binary). Note that codes to modify **clifm**'s settings (as described above) are not available here.

If a directory contains a file named `.cfm.in`, **clifm** will execute (via the system shell) its content when **entering** this directory (before listing files). If the file is named rather `.cfm.out`, its content will be executed immediately after **leaving** this directory (and before listing the new directory's content).

For example, if you want a simple notification whenever you enter or leave your home directory, create both `.cfm.in` and `.cfm.out` in the home directory with the following content:

For `.cfm.in`:
```sh
printf "Entering %s ..." "$PWD" && read -n1 && clear
```

For `.cfm.out`:
```sh
printf "Leaving %s ..." "$OLDPWD" && read -n1
```

A more useful example: Automatically remove temporary files from the current directory using the `.cfm.in` file.

```sh
find . -regextype posix-egrep -regex '\./(.*~$|#.*#$|\.~.*#$|~\$.*)' -exec rm -f {} \;
```
Or, to remove files older than 5 days: 
```sh
find . -mtime +5 -exec rm -f {} \;
```

> [!TIP]
> The same can be achieved using a [profile command](https://github.com/leo-arch/clifm/wiki/Specifics#profile-file).

---

## Workspaces

<p align="center"><img src="https://i.postimg.cc/ZKNZVnxz/prompt2.png"></p>

Note: The above image shows **clifm** running in the first workspace (`[1]`)

**Clifm** supports up to eight workspaces (also known as `tabs`). Each workspace has its own persistent path (or current directory), though everything else, like profile, settings, and selected files, is shared among workspaces. Workspaces allows the user to easily switch between the most used directories: do one thing in a workspace and then switch to a second or third one to continue working.

To switch between workspaces you can use the [`ws` command](https://github.com/leo-arch/clifm/wiki/Introduction#ws) or press <kbd>Alt+[1-4]</kbd>. For example, to switch to workspace 3:

```sh
ws3
```

or 

<kbd>Alt+3</kbd>

Via the `WorkspaceNames` option in the configuration file you can name your workspaces whatever you like. For example, setting `WorkspaceNames` to `"1=α,2=β,3=γ"` you have the frist three workspaces named as the first three greek letters. Workspace names can be used in place of workspace numbers:

```sh
ws NAME
``` 

Tab completion is available for workspaces. Type `ws <TAB>` to get the list of available workspaces (by name, if defined, of by number).

You can also select your starting workspace via command-line parameters using the `-w`, `--workspace` option. This option can be used in combination with positional parameters to set the starting path as well. So, to start in `/etc` in the fourth workspace, run **clifm** as follows:

```sh
clifm -w4 /etc
```

By default, the prompt displays the current workspace number (or name, if defined) enclosed in square brackets, as shown in [interface description image](https://github.com/leo-arch/clifm/wiki/Introduction#interface).

### The _w:_ construct

To directly operate on a workspace (namely, the path it points to) you can use the `w:` construct followed by the workspace number or name. For example, to copy all .png files in the current directory to the third workspace (the directory it point to) you can enter:

```
c *.png w:3
```

which is crearly easier and shorter than the alternative procedure:

```
s *.png
ws 3
c sel
```

Press <kbd>TAB</kbd> after `w:` to get the list of available workspaces: `w:<TAB>`.

### Workspace settings

#### 1. Autocommands

Using the `@wsN` notation, where `N` is a workspace number [1-8], you can handle workspace settings in a persistent way. For example, to have the second workspace listing files always in long view, add this line to the `autocommands` section in the configuration file:

```sh
autocmd @ws2 lv=1
```

See the [autocommands section](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands) for more information.

#### 2. Private workspace settings

Except when some autocommand is defined (see above), all settings, as defined in the configuration file, are by default applied to all workspaces. In the same way, changing settings in a workspace (either via the command line or keyboard shortcuts) affects _all_ workspaces. In other words, settings are by default global.

However, you can use private settings for workspaces using the `PrivateWorkspaceSettings` option in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc). If set to `true`, settings changed in the current workspace are kept private to that workspace and made persistent (for the current session only), even when switching workspaces. This is the list of currently supported options (mostly those controlling the list of files):

| Option | Command/keybinding |
| --- | --- |
| `Color scheme` | `cs` |
| `Dirs first` | `Alt+g` |
| `Files counter` | `fc` |
| `Filter` | `ft` |
| `Hidden files` | `Alt+.` |
| `Long view` | `Alt+l` |
| `Light mode` | `Alt+y` |
| `Max files` | `mf` |
| `Only dirs` | `Alt+,` |
| `Pager` | `pg` |
| `Sort` | `st`, `Alt+z / Alt+x` |
| `Toggle max name length` | `Ctrl+Alt+l` |

Bear in mind:
1. Workspace options set via autocommands (see point 1 in this section) override any of the above options.
2. These settings are local and will not be kept across **clifm** runs. At startup, all workspaces are initialized using the values set in the configuration file, which are global. 

The only truly persistent setting for workspaces (leaving autocommands aside) is the current path. Each workspace's path is stored in `$XDG_CONFIG_HOME/clifm/profiles/PROFILE/.last`, so that workspaces paths are persistent even across **clifm** runs.

Note that, when switching to a new, empty workspace, the current working directory is used as the new workspace path.

---

## Profiles

A profile is an independent and isolated set of settings for **clifm**. Though by default all new profiles are created with the default settings, each profile may have its own color color scheme (useful to clearly distinguish among profiles), its own command and directory history, files and interface settings, and so on.

There is no limit for the number of existent profiles.

Profile data is stored in `$XDG_CONFIG_HOME/clifm/profiles/PROFILE`.

### Creating profiles

To create a new profile you can start **clifm** with the `-P`, `--profile` option, specifying the profile name (for instance: `clifm -P new_profile`), or using the `pf` command as follows:

```
pf add new_profile
```

### Switching profiles

To switch between profiles while running **clifm**, issue this command:

```
pf set my_profile
```

You can also use <kbd>Ctrl+Atl+o</kbd> and <kbd>Ctrl+Atl+p</kbd> to switch to the previous and next profile respectively.

### Deleting a profile

To delete a profile, use, again, the `pf` command:

```
pf del my_profile
```

**NOTE**: Tab completion is available for profile names.

---

## Light mode

In default or normal mode, [fstatat(3)](https://www.man7.org/linux/man-pages/man3/fstatat.3p.html) is used to gather information about listed files. Since this function, especially when executed hundreds (and even thousands) of times, is quite time consuming, the **light mode**<sup>1</sup> was implemented as an alternative listing process omitting all calls to this function. Compared to the normal mode, **clifm** in light mode list files **40% faster**.<sup>2</sup> <sup>3</sup>

<sup>1</sup> Enable the light mode using the `-y, --light-mode` command-line option, the `LightMode` option in the configuration file, the [`lm` command](https://github.com/leo-arch/clifm/wiki/Introduction#lm) or pressing <kbd>Alt+y</kbd>.

<sup>2</sup> When using the long view, however, and since we need to display files information, **fstatat**(3) will be used anyway, so that the speed bust is mostly lost.

<sup>3</sup> For more performance information consult the [statistics section](https://github.com/leo-arch/clifm/wiki/Performance).

### What is lost when running in light mode?

Since we cannot rely on the information provided by **fstatat(3)**: 

* Only basic file classification is performed, namely, that provided by the `d_type` field of a `dirent` struct (see [readdir(3)](https://linux.die.net/man/3/readdir)), so that we cannot know in advance if a file is readable by the current user, if it is executable, if it has capabilities, if it is SUID, SGID, if a symlink is broken, and so on.

* The marker for selected files (`*`) is disabled: we use files inode and device number to identify selected files, but this information, again, is provided by **fstatat(3)**.

* The file extension check is ignored as well for performance reasons, so that the color per extension feature is disabled.

**Note**: Bear in mind, however, that in case of `d_type` returning a value of `DT_UNKNOWN`, **clifm** will fall back to **stat**(3) to get basic file classification: we might be facing a filesystem not returning the `d_type` value (in which case `DT_UNKNOWN` is returned for all file types), for example, loop devices.

---

## Read-only mode

Sometimes you may just want to browse the filesystem without actually modifying anything in it. See for example [this feature request](https://github.com/vifm/vifm/issues/768). **Clifm**'s `read-only` mode allows you to do exactly that: commands able to modify the filesystem (provided they were invoked directly and excplicitly) are disabled.<sup>1</sup> Note, however, that this mode provides only a weak and basic protection: aliased commands, plugins, scripts, etc. can still be executed as usual, no matter what commands they run.

When running in this mode, the prompt will let you know by printing `RO` at the left of the prompt. The color used to print this indicator can be customized via the `ro` color code in the color scheme file.<sup>2</sup>

To enable the read-only mode run **clifm** with `--readonly` or set the `Readonly` option to `true` in the config file.

<sup>1</sup> List of disabled commands: `ac`, `ad`, `bb`, `bl`/`bleach`, `br`/`bulk`, `c`, `dup`, `l`, `le`, `m`, `md`, `n`/`new`, `oc`, `paste`, `pc`, `r`, `rr`, `t`/`trash`, `tag`, `te`, `u`/`untrash`, and `vv`, plus the shell commands `cp`, `rm`, `mv`, `ln`, `mkdir`, `rmdir`, `link`, and `unlink` (in BSD systems, GNU command names are included as well: `gcp`, `grm`, `gmv`, and so on).

<sup>2</sup> Consult the [colors section](https://github.com/leo-arch/clifm/wiki/Customization#colors) for more information.

---

## Stealth mode

**Clifm**'s commitment to privacy and anonymity is reflected not only in the complete lack of spying and anti-privacy features in the source code (no data collection at all), but also via the so called `stealth mode`.

When running in stealth mode (_aka_ incognito or private mode) no file is read, just as no file is written to the filesystem: **clifm** runs entirely in memory, so that no trace of your presence is left on the host system (besides whatever remains in memory itself, including temporary files, stored in `P_tmpdir`, usually `/tmp`, and removed immediately after use).<sup>1</sup> Of course, the user still can modify the filesystem as she pleases via regular file management commands, but needles to say, this is not **clifm**'s responsibility.

Because no file is read, options and settings are set to the default values. However, this does not mean that customization is not possible in stealth mode. In fact, [command-line options](https://github.com/leo-arch/clifm/wiki/Introduction#command-line-options) and several [environment variables](https://github.com/leo-arch/clifm/wiki/Specifics#environment) have been implemented to make this possible. Note, however, that the use of environment variables, if not properly unset after use, somehow defeats the idea of a program running in stealth mode.

There is however one drawback: Since no file is read, all those features depending on files will not be available in stealth mode. Among these features we find: _permanent_ directory history and files selection, just as bookmarks, the jump database, logs, plugins, etc. 

To start **clifm** in stealth mode use the `-S, --stealth-mode` command-line option.

An uppercase `s` (by default bold blue) at the left of the prompt indicates that you are running in stealth mode.

<sup>1</sup> Nowadays, `/tmp` is almost always mounted as a `tmpfs` (RAM) filesystem. However, bear in mind that this is required neither by the [POSIX](http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap10.html) nor the [FSH](https://www.pathname.com/fhs/pub/fhs-2.3.html#TMPTEMPORARYFILES) standards: even running in stealth mode, **clifm** might be writing to disk after all.

### Testing stealth mode

To make sure **clifm** will not access the filesystem while running in stealth mode, you can use **inotifywait**(1), from the  `inotify-tools` package, to monitor **clifm**'s directories as follows:<sup>1</sup>

```sh
inotifywait -m -r /usr/share/clifm/ ~/.config/clifm
```

Leave `inotiofywait` running and then launch **clifm** as usual (in stealth mode, of course). If some file is somehow accessed, `inotifywait` will immediately let you know.

<sup>1</sup> You can also use `fswatch`.

**NOTE**: If you only need to temporarily disable history, because you will enter some sentive information in the command line, you can prevent your commands from being written to the history file by disabling history. Enter `history off`, that's all. Once you're done, reenable history: `history on`. Also, commands entered with a leading space will not be recorded at all. To disable history for the whole session use the `--no-history` command-line switch.

---

## Disk usage analyzer

When running in disk usage analyzer mode (`-t, --disk-usage-analyzer` or <kbd>Alt+Tab</kbd> / <kbd>Ctrl+Alt+i</kbd>) **clifm** allows you to navigate the files system having file sizes for each entry in the current directory in view: here you can operate on files as usual, for example, removing unneeded/old large files. It is equivalent to `--long-view --sort=size --total-size --group-dirs=false`.

The total size of the current directory, plus the name and size of the largest file, will be printed after the list of files.

Sizes are apparent sizes by default (can be changed using `--physical-size`) and calculated using powers of 1024. To use powers of 1000 instead use the `--si` switch.

It could be a good idea to run with the `--disk-usage` command-line switch to keep in sight free/total size of the current files system as well.

**Note**: A plugin, [disk_analizer.sh](https://github.com/leo-arch/clifm/blob/master/plugins/disk_analyzer.sh), bound by default to the `da` action, is also available to perform a similar function using **du**(1) and [fzf](https://github.com/junegunn/fzf).

---

## Desktop notifications

Errors, warnings, and notices are displayed using dekstop notifications instead of being printed immediately before the next prompt.

To enable this feature use the `--desktop-notifications` command-line flag or the `DesktopNotifications` option in the configuration file (<kbd>F10</kbd>). Supported values are: `kitty`, `system`, or `false`. 

If set to `kitty`, notifications are displayed using the [Kitty Notifications Protocol](https://sw.kovidgoyal.net/kitty/desktop-notifications/) (requires the Kitty terminal or a terminal supporting this protocol).

If set to `system`, notifications are displayed using one of the following commands:

| OS | Command |
| --- | --- |
| `Linux/BSD` | `notify-send -u "TYPE" "TITLE" "MSG"` |
| `macOS` |  `osascript -e 'display notification "MSG" subtitle "TYPE" with title "TITLE"'`
| `Haiku` | `notify --type "TYPE" --title "TITLE" "MSG"` |

**Note**: It is the notification daemon itself who takes care of actually printing notifications on your screen. For troubleshoting, consult your daemon's documentation.

**Disclaimer**: A working notification system is required for this feature to work. See https://wiki.archlinux.org/title/Desktop_notifications

**Tip**: You can always check notifications using the [`msg` command](https://github.com/leo-arch/clifm/wiki/Introduction#msg-messages).

---

## Security

Since **clifm** executes OS commands, it needs to provide a way to securely run these commands, specially when it comes to untrusted environments. Two features are provided to achieve this aim:

* Secure environment
* Secure commands

Both features are aimed to protect the program and the system as such from malicious input, either coming from environment variables or from indirect input, that is to say, input coming not from the command line (which is to be taken as trusted input), but from files: this is the case of default associated applications (the `mime` command), aliases, plugins, autocommands, (un)mount commands (via the `net` command), just as profile and prompt commands.

In an untrusted environment, an attacker could cause unexpected and insecure behavior (even command injection) using environment variables,<sup>1</sup> or inject malicious commands via indirect input, commands which will be later executed by **clifm** without the user's consent (i.e. automatically). This is why we provide a mechanism to _minimize_ this danger: if running in an untrusted environment, the secure environment and secure commands features are there to prevent (at least as far as possible) this kind of attacks.<sup>2</sup>

<sup>1</sup> See the [Shellshock vulnerability](https://en.wikipedia.org/wiki/Shellshock_(software_bug))

<sup>2</sup> For increased security you can run **clifm** sandboxed via some application like [firejail](https://github.com/netblue30/firejail) (the `ranger` profile, provided by default by `firejail`, can be used for **clifm** as well):

```
firejail --proflie=ranger clifm
```

---

### A) Secure environment

Programs inherit the environment from the parent process. However, if this inherited environment is not trusted, not secure, it is always a good idea to sanitize it using only sane values, preventing thus undesired and uncontrolled input that might endanger the program and the system itself.

The `secure-environment` function forces **clifm** to run on such a sanitized environment.

There are two secure-environment modes: regular and full. To enable the regular mode, run **clifm** with the `--secure-env` command-line option. Otherwise, enable the full mode using `--secure-env-full`.

**a)** `Regular`: in this mode, the inherited environment is cleared, though a few variables are preserved to keep **clifm** running as stable as possible. These preserved variables are: **TERM**, **DISPLAY**, **LANG**, **TZ**, and, if fzf tab completion mode is enabled, **FZF_DEFAULT_OPTS**.

The following variables are set in an environment agnostic way (that is, securely):
* **HOME**, **SHELL**, and **USER** are retrieved using **getpwuid(3)**
* **PATH** is set consulting **_PATH_STDPATH** (or **_CS_PATH** if the former is not available)
* **IFS** is set to a sane, hard-coded value: " \n\t" (space, new line, and horizontal TAB)

As a plus:

1. Core dumps are disabled.<sup>1</sup>
2. The umask value is set to `0077` at startup, and the files creation mode (if using the [`new` command](https://github.com/leo-arch/clifm/wiki/Introduction#n-new)) is forced to `0600` for files and `0700` for directories.
3. Non-standard file descriptors (>2) are closed.
4. SUID/SGID privileges, if any, are dropped (since 1.15.10).
5. [Autocommand files](https://github.com/leo-arch/clifm/wiki/Specifics#autocommand-files-cfmin-and-cfmout) are never read (since 1.17.7).

<sup>1</sup> If you still need core dumps, you can compile using the **ALLOW_COREDUMPS** flag. See the [compilation page](https://github.com/leo-arch/clifm/tree/master/src#compiling-features-inout) for more information.

**b)** `Full`: this mode is just like the regular mode, except that _nothing is imported from the environment at all_ and only **PATH**, **HOME**, **SHELL**, **USER**, and **IFS** are set (as described above). Everything else remains unset, and it's the user's responsibility to set environment variables (via the `export` function) as needed. In this case, you might want to set, at least, **TERM**, **LANG**, and **TZ**, and, if running in a graphical environment, **DISPLAY**.

Be aware that enabling `secure-environment` (specially in full mode) might break some functions and/or programs, depending on the system configuration.

Consult the [resources section](https://github.com/leo-arch/clifm/wiki/Resources#sanitized-environment) for more information.

---

### B) Secure commands

Some commands are automatically executed by **clifm**: (un)mount commands (via the `net` command), opening applications (via `Lira`), aliases, and plugins, just as prompt, profile, and autocommands. These commands are read from a configuration file and then executed. Now, if an attacker has access to any of these files, they might force **clifm** to run any arbitrary command, and thereby possibly exposing the whole system. 

Every time a command is thus _automatically_ executed via the system shell (i.e. without the user's direct consent), the secure commands function performs four different, though intrinsically related tasks aimed to mitigate command injection and/or unexpected behavior:

**a**) Plugins are disabled: plugins are basically a set of external commands, and as such, inherently insecure.

**b**) Only command _base names_ are allowed: `nano`, for instance, is allowed, while `/usr/bin/nano` is not. In this way we can guarantee that only commands found in a sanitized **PATH** (see the point `d` below) will be executed. This is done in order to prevent the execution of custom binaries/scripts, for example: `/tmp/exec_file`.

**c)** Commands are validated using a **whitelist** of safe characters (mostly to prevent stream redirection, conditional execution, and so on, for example, `your_command;some_injected_command`). This set of safe characters slightly vary depending on the command being executed (because they allow different syntaxes):

* Net command: `a-zA-Z -_.,/=`
* Prompt, profile, autocommands: `a-zA-Z -_.,/"'`
* Mime command: `az-AZ -_.,%&`<sup>1</sup>

<sup>1</sup> Though _Lira_, who takes care of automatically choose available applications to open a given file, does not execute commands via the system shell, it still allows the user to use environment variables (like **TERM** and **EDITOR**), and insofar as the content of these variables comes from an untrusted source (the environment), this content must be checked as well. Needless to say, _Lira_ allows the use of a single ampersand character to run the opening application in the background. However, two consequtive ampersand characters are not allowed: this construct conditionally executes a second, possibilly arbitrary command, next to the first one (supposedly the opening application).

Commands containing _at least one_ unsafe character will be rejected. Of course, we cannot (and should not) prevent what looks like legitimate, benign commands from being executed. But we can stop commands that, in an untrusted environment, look suspicious. This is specially the case of stream redirection (`>`), pipes (`|`), sequential (`;`) and conditional execution (`&&`, `||`), command substitution (`$(cmd)`), and environment variables (`$VAR`).

**d)** A [sanitized environment](#a-secure-environment) is set.

To enable the secure-commands mode use the `--secure-cmds` command-line switch. Note that secure-environment is implied: running `clifm --secure-cmds` is equivalent to `clifm --secure-cmds --secure-env`. To run on a **fully** sanitized environment, run as follows: `--secure-cmds --secure-env-full`.

Consult the [resources section](https://github.com/leo-arch/clifm/wiki/Resources#secure-commands) for more information.

**Note**: If security is a concern, you might want to take a look at the [stealth mode](https://github.com/leo-arch/clifm/wiki/Specifics#stealth-mode) as well.

---

### A Note about Secure Deletion

When security is at stake, securely deleting files is one of those things that always comes to the forefront, and for very good reasons: deleting a file is not as simple or clear as it might seem at first sight. You don't simply delete a file, at least not with standard commands or applications, such as **rm**(1).

As Dave MkCay states: "When you delete a file with rm, the filesystem frees up the appropriate inode and adjusts the directory file. This marks the space on the hard drive that the file used to occupy as unused. Imagine you walk into a library and go through the card index, find a book’s catalog card, and rip it up. The book is still on the shelf. It’s just harder to find."<sup>1</sup>

In very brief terms, this is why secure deletion is a real issue when it comes to security/privacy/anonimity: by normal means, the deleted file is still there, and as such, it can be recovered by means of specific procedures and commands, such as `untrash` and company.<sup>2</sup>

Now, why don't we provide a built-in mechanism to securely delete files?

**1)** Today, solid state drives (SSD) are the standard, but traditional secure deletion mechanisms only work for mechanical drives (HHD).

**2)** The only secure means of protecting your data is via drive encryption (provided as an option by most distributions nowadays at installation time)

**3)** Even if we decide to implement such mechanism, we could only wrap some external command (like `shred`): writing a secure deletion algorithm from scratch is simply a bad idea: not only it is hard to implement, but there are good, perfectly valid alternatives out there. Wrapping a command is mostly aimed to simplify the command's operation under some specific circunstance or environment by taking some sane, default decisions (regarding option parameters, for example). But when it comes to sensible operations like securely deleting files, such decisions should not be made in advance.

**4)** If, despite all the above, you really want to securely delete some files, you still can use the command line as usual from within **clifm** itself: issue the command you want, that's all. Take a look at [shred(1)](https://linux.die.net/man/1/shred), [wipe(1)](https://linux.die.net/man/1/wipe), and the `secure-delete` suite.

<sup>1</sup> https://www.howtogeek.com/425232/how-to-securely-delete-files-on-linux/ \
<sup>2</sup> Consult the [resources page](https://github.com/leo-arch/clifm/wiki/Resources#secure-deletion) for more information

---

### A Note on Tiling Window Managers and Terminal Multiplexers

Since version 1.6, **clifm** implements a feature called `refresh-on-resize`: it will attempt to keep the contents of the screen, mostly the file list, in sync with the terminal window's size. This feature is specially relevant for tiling window managers and terminal multiplexers, where opening applications and/or files usually implies creating new windows and resizing existing ones.

The procedure is quite simple, but twofold (depending on whether the application/file was opened in foreground or in the background):

#### a. Foreground applications:

The opening application is executed as usual. **clifm**'s screen remains untouched while the process is running (in a separate window). Once it finishes, the screen (provided it has been resized by the window manager) is automatically updated and put in sync with the new terminal window size.

#### b. Background applications:

Just like in the case above, the opening application is executed in a new window and **clifm**'s screen remains untouched. Normally, the focus will be on the new window. Change the focus to **clifm**'s window and press <kbd>Enter</kbd> to update the screen.

The same thing applies when you close the window of the application running in the background: the window manager will automatically switch the focus to **clifm**'s window, and you only need to press <kbd>Enter</kbd> to udate the screen contents.

If creating new windows (usually by pressing <kbd>MOD-Enter</kbd>), the procedure is the same: go back to **clifm**'s window and press <kbd>Enter</kbd> to update the screen.

Briefly put, **when running applications in the foreground everything should be automatic. If running in the background, by contrast, press <kbd>Enter</kbd>**.
