# Introduction

## What is CliFM?

CliFM is, as its very name suggests, a **Command Line Interface File Manager for the Unix terminal**. And it is it in the strictest sense of the word. Indeed, whenever we think of terminal file managers (FM's), we almost immediately think of curses-based FM's; and the reason is quite simple: because *in fact*, almost all, if not all, terminal FM's happen to be curses-based. But this does not imply at all that they are actually the same thing; terminal FM's need not to be curses-based. And CliFM is the living proof of this: a non-curses terminal FM that, as such, never hides the command line, but works along with it extending the shell capabilities: bookmarks, files selection, files previews, bulk rename, directory jumper, profiles, resource opener, git integration, plugins, and more.

Briefly put, CliFM is a full-featured, non-curses terminal FM. And insofar as it is written in C with performance in mind, it is really fast and lightweight.

## Should I try CliFM?

The answer is quite straightforward: it all depends on what you need.

However, there are a couple of points that deserve consideration:

1) Since CliFM does not rely on curses, **it does not hide the shell**: it is always there just as if you were in your terminal, typing commands as usual. You can type shell commands along with CliFM internal commands, for both are just "typing commands".

2) Nonetheless, **no feature is lost**: whatever can be done in any other file manager can be done in CliFM as well. The plugins system indeed is designed with this purpose in mind: to easily extend (even with simple shell scripts) CliFM functionalities.

Even if you really miss curses, the `fzfnav` plugin (binded by default to the '-' actions (just press '-' and then <kbd>Enter</kbd>); <kbd>Alt+-</kbd>, works as well), allows you to navigate the filesystem via `FZF` (including `file previews` implemented via `Ueberzug`), and thereby using a curses interface. Not even curses is lost!

Users really used to the command line will feel really comfortable with a non-curses FM, for the simple reason that it just sticks to the command line. In fact, the amazing power of Unix comes, not from the GUI, neither from the TUI, but from the CLI, from the command line interface. This is why we strongly believe that Unix lovers, just like us, will really appreciate a non-GUI, non-curses, shell-like or truly command line interface file manager. This is our motto: Stick to the CLI.

## Main design and goals

### Design decisions

The main key to CLiFM's design is, as you can guess, the decision **not to rely on the curses interface**. Do we avoid curses because it is bad? NOT AT ALL. Curses is in fact an amazing library, and curses FM's are just great. We decided to leave curses aside mainly because a non-curses FM deserves to exist. After all, Unix and FLOSS software are the land of freedom, and freedom imply choices, and choices imply alternatives.

So, without curses, the question is: How do we access files? The obvious answer is: "Like in the shell, via filenames". But there's still another option: numbers, that is to say, numbers corresponding to each listed filename: it is easier to type just "1" than an entire filename. This is what we call ELN, namely, "Entry List Number". And thereby, the curses interface was replaced by **a fully command line interface using both filenames and ELN's**.

In a purely command line environment we can only type commands; and that's what we did. But in order to make our commands easy and fast we needed to implement really **short commands**, ideally one character long (most of them supporting also a long alternative).

But typing could be cumbersome and tricky sometimes, specially when it comes to long filenames or paths. The same goes for numbers, or ELN's: is this number really the number of the file I want? To address this issue, and because this is the traditional command line way, we build a **completion/expansion system** based on **readline**(3). The TAB key is the command line best friend. And do not think we didn't try alternatives to readline. But for better or worse it is the most complete line editing library out there.

### Goals

[Keep it short and simple](https://en.wikipedia.org/wiki/KISS_principle); do whatever needs to be done in the easiest and shortest way. Overengineery is not allowed. CliFM want's **simplicity**.

**Speed and performance**: Indeed, we devoted much of our programming abilities to ensure the best possible performance. We wanted a really fast and lightweight file manager. Speed and performance is perhaps the main consequence of simplicity.

**Power, features, and extensibility**: A file manager that can perform only basic file operations is just half file manager. If not a file manager, what is supposed to perform the remaining, non-basic file operations? CliFM is intended to be thus a full-featured file manager. However, this imposed us a challenge: how to remain fast and simple and, at the same time, provide advanced features? Some of these features (like the jump function) are built into the source code, and others are implemented externally, so to say, via a simple plugins system, in order not to over complicate and overload what should remain as simple as possible. This plugins system is what makes CliFM a flexible and extensible file manager.

**Customization**: Customization is not really a need, or at least, not a program's need. It is however more like a good and friendly gesture towards the user. The ability of making the program fit my needs and preferences, to adapt it to my own system and environment, the ability to play and tinker with the program, is something that, for very good reasons, users really appreciate. The more a program is "mine", the less alien it is for me. And after all, every piece of (free) software is (or at least should be) devoted to the users.

**Portability**: Portability is also important to us, but for the time being we have devoted much more attention to performance than to portability. Nonetheless, CLiFM is working fine not only on Linux, of course, but also on FreeBSD, and not only on X86_64 architectures, but on i386 and ARM machines as well.

Needles to say, to build a friendly, collaborative community around CliFM is one of our main aims.

## Installation

### Dependencies:

`glibc` and `coreutils`, of course, but also `libcap`, `acl`, `file`, and `readline`. For Archlinux users, all these dependenciess are part of the `core` repository. In Debian systems two packages must be installed before compilation: `libcap-dev` and `libreadline-dev`. In Fedora based systems you need `libcap-devel` and `readline-devel`.

Optional dependencies: `sshfs`, `curlftpfs`, and `cifs-utils` (for remote filesystems support); `atool`, `archivemount`, `genisoimage`, `p7zip`, and `cdrtools` (for archiving and compression support), and `icons-in-terminal` to enable the icons feature.

### Compiling and Running CliFM:

#### Arch Linux

You'll find the corresponding packages on the AUR: the [stable](https://aur.archlinux.org/packages/clifm) and the [development](https://aur.archlinux.org/packages/clifm-git) version. 

Of course, you can also clone, build, and install the package using the PKGBUILD file:

```
$ git clone https://github.com/leo-arch/clifm.git
$ cd clifm
$ makepkg -si
```

#### Debian-based
**NEW**: A .deb package (for x86_64) is now available in [Releases](https://github.com/leo-arch/clifm/releases).

#### Other Linux distributions (or FreeBSD):

1. Clone the repository

```
$ git clone https://github.com/leo-arch/clifm.git
$ cd clifm
```

2. Run `make` as follows:

```
$ sudo make install
```


## Getting help

There are several ways of getting help in CliFM. Once in the program, enter `?` to see a minimal list of options, commands, and keybindings,
or press <kbd>F1</kbd> to access the manpage (you will find the full description/help here), <kbd>F2</kbd> to go to the COMMANDS section of th manpage, or <kbd>F3</kbd> to go to the KEYBOARD SHORTCUTS section. A convenient way of getting full information about CliFM commands is via the `ih` action, binded by default to the interactive help plugin (`ihelp.sh`). Just type `ih` to run the plugin (it depends on `FZF`) and select the command you want to obtain information about it.


## Interface

![interface](https://github.com/leo-arch/clifm/blob/master/images/interface.png)

## Command line options

| Short | Long | Description |
| --- | --- | --- |
| `-a` | `--no-hidden` | Do not show hidden files (default) |
| `-A` | `--show-hidden` | Show hidden files |
| `-b` | `--bookmarks-file=FILE` | Specify an alternative bookmarks file |
| `-c` | `--config-file=FILE` | Specify an alternative configuration file |
| `-e` | `--no-eln` | Do not print ELN (entry list number) at the left of each filename |
| `-f` | `--no-folders-first` | Do not list folders first |
| `-F` | `--folders-first` | List folders first (default) |
| `-g` | `--pager` | Enable the pager |
| `-G` | `--no-pager` | Disable the pager (default) |
| `-h` | `--help` | Show help and exit |
| `-i` | `--no-case-sensitive` | No case-sensitive files listing (default) |
| `-I` | `--case-sensitive` | Case-sensitive files listing |
| `-k` | `--keybindings-file=FILE` | Specify an alternative keybindings file |
| `-l` | `--no-long-view` | Disable long view mode (default) |
| `-L` | `--long-view` | Enable long view mode |
| `-m` | `--dirhist-map` | Enable the directory history map |
| `-o` | `--no-list-on-the-fly` | `cd` works as the shell **cd**(1) command |
| `-O` | `--list-on-the-fly` | `cd` lists files on the fly (default) |
| `-p` | `--path=PATH` | Use PATH as CliFM starting path |
| `-P` | `--profile=PROFILE` | Use (or create) PROFILE as profile |
| `-s` | `--splash` | Enable the splash screen |
| `-S` | `--stealth-mode` | Leave no trace on the host system. Nothing is read from any file nor any file is created: all settings are set to the default value. However, most settings can be controlled via command line options |
| `-u` | `--no-unicode` | Disable unicode |
| `-U` | `--unicode` | Enable unicode to correctly list filenames containing accents, tildes, umlauts, non-latin letters, etc. This option is enabled by default |
| `-v` | `--version` | Show version details and exit |
| `-w` | `--workspace=NUM` | Start in workspace NUM |
| `-x` | `--ext-cmds` | Allow the use of external, shell commands |
| `-y` | `--light-mode` | Enable the light mode |
| `-z` | `--sort=METHOD` | Sort files by METHOD, where METHOD could be: 0 = none, 1 = name, 2 = size, 3 = atime, 4 = btime, 5 = ctime, 6 = mtime, 7 = version, 8 = extension, 9 = inode, 10 = owner, 11 = group |
| | `--case-ins-dirjump` | Consult the jump database ignoring case |
| | `--case-ins-path-comp` | TAB complete paths ignoring case |
| | `--cd-on-quit` | Write last visited path to $XDG_CONFIG_HOME/clifm/.last to be accessed later by a shell function. See the manpage |
| | `--color-scheme=NAME` | Use color scheme NAME |
| | `--cwd-in-title` | Print current directory in terminal window title |
| | `--disk-usage` | Show disk usage (free/total) for the filesystem to which the current directory belongs |
| | `--enable-logs` | Enable program logs |
| | `--expand-bookmarks` | Expand bookmark names into the corresponding bookmark paths. TAB completion for bookmark names is also available |
| | `--icons` | Enable icons |
| | `--icons-use-file-color` | Icons color follows file color |
| | `--list-and-quit` | List files and quit. It may be used in conjunction with -p |
| | `--max-dirhist` | Maximum number of visited directories to remember |
| | `--max-files=NUM` | List only up to NUM files |
| | `--max-path=NUM` | Set the maximum number of characters after which the current directory in the prompt line will be abbreviated to the directory base name (if \z is used in the prompt |
| | `--no-dir-jumper` | Disable the directory jumper function |
| | `--no-cd-auto` | By default, CliFM changes to directories by just specifying the corresponding ELN (e.g. '12' instead of 'cd 12'). This option forces the use of 'cd' |
| | `--no-classify` | Do not append filetype indicators |
| | `--no-clear-screen` | Do not clear the screen before listing directories |
| | `--no-colors` | Disable filetype colors for files listing |
| | `--no-columns` | Disable columned files listing |
| | `--no-files-counter` | Disable the files counter for directories. This option is especially useful to speed up the listing process; counting files in directories is expensive |
| | `--no-open-auto` | Same as no-cd-auto, but for files |
| | `--no-tips` | Disable startup tips |
| | `--no-welcome-message` | Disable the welcome message |
| | `--only-dirs` | List only directories and symbolic links to directories |
| | `--open=FILE` | Run as a stand-alone resource opener: open FILE and exit |
| | `--opener=APPLICATION` | Resource opener to use instead of 'lira', CliFM's built-in opener |
| | `--restore-last-path` | Save last visited directory to be restored in the next session |
| | `--rl-vi-mode` | Set readline to vi editing mode (defaults to emacs editing mode) |
| | `--share-selbox` | Make the Selection Box common to different profiles |
| | `--sort-reverse` | Sort in reverse order, for example: z-a instead of a-z, which is the default order) |
| | `--trash-as-rm` | The 'r' command executes 'trash' instead of 'rm' to prevent accidental deletions |

## Commands: Short summary

**NOTE**: TAB completion is available for long commands.

**NOTE 2**: Arguments enclosed in square brackets (`[]`) are optional.

| Short | Long |Options | Short description |
| --- | --- | --- | --- | 
| | | FILE/DIR | Open FILE or change to DIR. Auto-open (`ao`) and autocd (`acd`) should be set to on (default) |
| `/` | | PATTERN [-filetype] [-x] [DIR] | Search function. Ex: `/*.png` |
| `;`, `:` | | [CMD] | Run CMD via the system shell. If no CMD, just spawn a new system shell |
| `ac`, `ad` | | ELN/FILE ... n | Archive/compress (`ac`) or dearchive/decompress (`ad`) files |
| `acd` | `autocd` | [on, off, status] | Toggle autocd on/off |
| | `actions` | [edit] | List actions or edit the actions file |
| | `alias` | [import FILE] | List aliases or import them from FILE |
| `ao` | `auto-open` | [on, off, status] | Toggle auto-open on/off |
| `b` | `back` | [h, hist] [clear] [!ELN] | Go back to the previous directory in the directory history list |
| `bl` | | ELN/FILE ... n | Create symbolic links (in the current directory) for each specified file |
| `bm` | `bookmarks` | [a, add PATH] [d, del] [edit] [SHORTCUT, NAME] | Manage bookmarks |
| `br` |  `bulk` | ELN/FILE ... n | Bulk rename files |
|  `c`, `l`, `m`, `md`, `r` | | | Copy, symlink, move/rename, and delete files respectively |
| `cc` | `colors` | | Print the current list of color codes |
| `cd` | | [ELN/DIR] | Change directory to DIR |
| `cl` | `columns` | [on, off] | Toggle columns on/off |
| `cmd` | `commands` | | Show this list of commands |
| `cs` | `colorschemes` | [edit] [NAME] | List, set or edit color schemes |
| `ds` | `desel` | [*, a, all] | Deselect one or more selected files |
| | `edit` | [gen] [APPLICATION] | Edit or generate a new configuration file |
| `exp` | `export` | [FILE ...] | Export the current list of files to a temporary file |
| `ext` | | [on, off, status] | Toggle external commands on/off |
| `f` |  `forth`  | [h, hist] [clear] [!ELN] | Move forward in the directory history list |
| `fc` | `filescounter` | [on, off, status] | Toggle the files counter on/off |
| `ff` |  `folders-first` | [on, off, status] | Toggle list folders first on/off |
| `fs` | | | Print an extract from 'What is Free Software?', written by Richard Stallman |
| `ft` | `filter` | [unset] [REGEX] | Unset or set files filter to REGEX |
| `hf` |  `hidden` | [on, off, status] | Toggle hidden files on/off |
| | `history` | [clear] [-n] | List or clear commands history |
| | `icons` | [on, off] | Toggle icons on/off |
| `j`, `jc`, `jl`, `jp`, `jo`, `je` | | | Jump function |
| `kb` | `keybinds` | [edit] [default] | Handle keybindings |
| `lm` | | [on, off] | Toggle the light mode on/off |
| | `log` | [clear] [on, off, status] | Enable, disable, list or clear command logs |
| `mf` | | NUM | List only up to NUM files (-1 to unset) |
| `mm` | `mime` | [info ELN/FILENAME] [edit] | Handle default applications | 
| `mp` | `mountpoints` | | List available mountpoints and change the current working directory to the selected mountpoint |
| `msg` | `messages` | [clear] | List or clear program messages |
| `n` | `net` | [smb, ftp, sftp]://ADDRESS [OPTIONS] | Access a remote file system |
| `o` | `open` | ELN/FILE [APPLICATION] | Open FILE |
| | `opener` | [default] [APPLICATION] | Set opener to APPLICATION (or Lira if `default`) |
| `p`, `pr` | `prop` | ELN/FILE ... n | Print file properties for ELN/FILE |
| | `path`, `cwd` | | Print the current working directory. |
| `pf` | `prof`, `profile` | [ls, list] [set, add, del PROFILE] | Handle profiles |
| `pg` | `pager` | [on, off, status] | Toggle Mas, the built-in pager, on/off |
| | `pin` | [FILE/DIR] | pin a file or directory |
| `q`, `Q`, | `quit`, `exit` | | Gracefully quit CliFM |
| `rf` | `refresh` | | Refresh the screen, that is, reprint files in the current directory and update the prompt |
| `rl` | `reload` | | Reload all settings, except those passed as command line arguments, from the configuration file |
| `s` | `sel` | ELN/FILE ... n [[!]PATTERN] [-filetype] [:PATH] | Select files |
| `sb` | `selbox` | | Show the elements currently contained in the Selection Box| 
| | `shell` | [SHELL] | Print or set default shell for CliFM | 
| | `splash` | | Show the splash screen |
| `st` | `sort` | [METHOD] [rev] | Set sort method to METHOD |
| `t`, `tr` | `trash` | [ELN/FILE ... n] [ls, list] [clear] [del, rm] | Trash files |
| `te` | | FILE(s) | Toggle executable bit on FILE(s) |
| | `tips` | |  Print the list of CliFM tips | 
| `u` | `undel`, `untrash` | [*, a, all] | Undelete/untrash files |
| `uc` | `unicode` | [on, off, status] | Toggle unicode on/off |
| | `unpin` | | Unpin pinned directory |
| `v`, `vv` | `paste` | sel [DESTINY] | Copy or paste (selected) files into DESTINY (current directory if DESTINY is omitted) |
| `ver` | `version` | | Show CliFM version details |
| `ws` | | [NUM, +, -] | Switch workspaces |
| `x`, `X` | | [DIR] | Open DIR, or the current if DIR is not specified, in a new instance of CliFM (as root if `X`, as unprivileged user if `x`) | 

## Commands: Detailed description

