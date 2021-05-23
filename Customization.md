# Customization

## The Prompt

CliFM's prompt is built from the Prompt line in the configuration file following almost the same escape codes and rules used by the Bash prompt, except that it does not accept shell functions (like conditionals and loops). Command substitution (in the form `$(cmd)`), string literals, and escape codes can be used to build the prompt line and its colors. This is a list of supported escape codes:

| Escape code | Description |
| --- | --- |
| `\xnn` | The character whose hexadecimal code is `nn`. |
| `\e` | Escape character |
| `\h` | The hostname, up to the first dot (.) |
| `\u` | The username |
| `\H` | The full hostname |
| `\n` | A newline character |
| `\r` | A carriage return |
| `\a` | A bell character |
| `\d` | The date, in abbreviated form (ex: “Tue May 26”) |
| `\s` | The name of the shell (everything after the last slash) currently used by CliFM
| `\S` | Current workspace number |
| `\l` | Print an 'L' if in light mode |
| `\P` | The current profile name |
| `\t` | The time, in 24-hour HH:MM:SS format |
| `\T` | The time, in 12-hour HH:MM:SS format |
| `\@` | The time, in 12-hour am/pm format |
| `\A` | The time, in 24-hour HH:MM format |
| `\w` | The full current working directory, with $HOME abbreviated with a tilde |
| `\W` | The basename of $PWD, with $HOME abbreviated with a tilde |
| `\p` | A mix of the two above, it abbreviates the current working directory only if longer than PathMax (a value defined in the configuration file). |
| `\z` | Exit code of the last executed command. It prints `:)` if success and `:(` in case of error ||
| `\$` | `#`, if the effective user ID is 0 (root), and `$` otherwise |
| `\nnn` | The character whose ASCII code is the octal value `nnn` |
| `\\` | A literal backslash |
| `\[` | Begin a sequence of non-printing characters. This is mostly used to add color to the prompt line |
| `\]` | End a sequence of non-printing characters |

By default, for example, CliFM's prompt line is this: 

`[\[\e[0;36m\]\S\[\e[0m\]]\l \A \u:\H \[\e[0;36m\]\w\n\[\e[0m\]\z\[\e[0;34m\] \$\[\e[0m\]`

which once decoded should be something like this:

![prompt](https://github.com/leo-arch/clifm/blob/master/images/prompt.png)

A more "classic" prompt could be construed as follows:

`\u@\U \w> `

or, using now command substitution:

`$(whoami)@$(hostname) $(pwd)> `

A bold red 'R' at the left of the prompt reminds the user that the program is running as root. A bold green asterisk indicates that there are elements in the Selection Box. In the same way, a yellow 'T' means that there are currently files in the trash can, just as a bold blue 'S' means that the program is running in stealth mode. Finally, CliFM makes use of three kind of messages: errors (a red 'E' at the left of the prompt), warnings (a yellow 'W'), and simple notices (a green 'N').

---

## Colors

Colors are specified using the same format used by **dircolors**(1) and the `LS_COLORS` environment variable, namely, a colon separated list of
codes with this general format: `filetype=color`. This is the list of filetype codes:

               di = directory
               ed = empty directory
               nd = directory with no read permission
               ne = empty directory with no read permission
               fi = regular file
               ef = empty regular file
               nf = file with no access permission
               ln = symlink
               mh = multi-hardlink file
               or = orphaned or broken symlink
               bd = block device
               cd = character device
               pi = FIFO, pipe
               so = socket
               su = SUID file
               sg = SGID file
               tw = sticky and other writable directory
               st = sticky and not other writable directory
               ow = other writable directory
               ex = executable file
               ee = empty executable file
               ca = file with capabilities
               no = unknown filetype
               uf = unaccessible files (fstatat(3) error)

The following codes are used for different elements in the CliFM interface:

               bm = bookmarked directory in the bookmarks screen
               el = ELN color
               mi = misc indicators color (disk usage, sort method, bulk rename)
               tx = command line text color
               df = default color
               dc = files counter color
               wc = welcome message color
               dh = directory history index color
               dl = dividing line color
               li = selected files indicator color
               ti = trash indicator color
               em = error message indicator color
               wm = warning message indicator  color
               nm = notice message indicator color
               si = stealth mode indicator color

Color codes are just traditional ANSI color codes less the escape character and the final 'm'. Thus, for instance, if you want non-empty directories to be bold blue, add this to the `FiletypeColors` line in the corresponding color scheme file: `di=01;34`. If you want ELN's to be red, add this code to the `InterfaceColors` line: `el=00;31`

Color codes can be used for file extensions as well using this format: `*.ext=color`. For example, to print C source files in bold green, add this to the `ExtColors` line in the corresponding color scheme file: `*.c=01;32`

Though by default CliFM uses only 8 colors, you can use 256 and RGB colors as well. Example: `fi=04;38;2;245;76;00;48;2;00;00;255` will print regular files underlined and using a bold orange RGB color on a blue background. In this case, just make sure to use a terminal emulator supporting RGB colors. To test your terminal color capabilities use the `colors.sh` script (in the plugins directory).

Filetype and file extension colors, just as interface colors, are specified by the current color scheme and can be modified as you wish (see the [cs]() command).

To see a colored list of the currently used file color codes run `cc` or `colors` in CliFM.
