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

```
[1] 13:45 user:hostname /my/path
:) $
```

with the workspace number and the path printed in cyan and the dollar sign in blue.

A more "classic" prompt could be construed as follows:

`\u@\U \w> `

or, using now command substitution:

`$(whoami)@$(hostname) $(pwd)> `

A bold red 'R' at the left of the prompt reminds the user that the program is running as root. A bold green asterisk indicates that there are elements in the Selection Box. In the same way, a yellow 'T' means that there are currently files in the trash can, just as a bold blue 'S' means that the program is running in stealth mode. Finally, CliFM makes use of three kind of messages: errors (a red 'E' at the left of the prompt), warnings (a yellow 'W'), and simple notices (a green 'N').
