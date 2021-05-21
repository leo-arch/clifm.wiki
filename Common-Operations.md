# Common Operations

## ELN's

The expression `ELN` is crucial for CliFM. It stands for `Entry List Number` and could be used for any operation involving filenames in the current directory. For example, given the following list of files:

<p align="center"><img src="https://github.com/leo-arch/clifm/blob/master/images/icons2.png" /></p>

we see that the ELN corresponding to the `Documents` directory is `5`. So, we can change to this directory either using its filename or its ELN:

Entering `Documents` is thus equivalent to just `5`; both will `cd` into the `Documents` directory.

Of course, any file operation (be it internal or external) could be used instead. For example:

`s5`, to select the directory

`r5`, to remove the directory

**NOTE**: In the case of internal commands, ELN's could be written **fused** to the command name, as in this case (`s5` indeed is equivalent to `s 5`). However, this does not apply to external commands.

or, using now a shell, external command:

`diff 5 6`, to compare two files, in this case `Documents` and `Downloads` directories.

**ELN ranges** are also understood:

`s1-5 9-12`

`file 3-7`

### Completions
For both filenames and ELN's **TAB completion** is available. The procedure is as straightforward as well known:

`5 -> TAB -> Documents`

`Doc -> TAB -> Documents`

## Navigation
| Action | Command | Keybinding
|---|---|---|
| Change directory to DIR | DIR | |
| Change to HOME | cd | Alt-e / Home |
| Change to / | / | Alt-r |
| Go back | b | Shift-Left / Alt-j |
| Go forward | f | Shift-Right / Alt-k | 
| Switch workspaces | ws[1-8] | Alt-[1-4] |
| Reprint files in current directory | rf | Ctrl-r |
| Go to parent directory | .. | Shift-up / Alt-u |
| Jump to /some/deep/directory* | j so dir |
| Go up 2 directories** | ... | |
| Bookmarks*** | bm | Alt-b |
| Change to pinned directory**** | , | |
| Change to mountpoint | mp | Alt-m |
| Change to last visited directory | | Ctrl-Alt-j |
| Change to first visited directory | | Ctrl-Alt-k |
| Print directory history | bh, fh | Alt-h |

**NOTES**

\* Only provided that `/some/deep/directory` has been already visited and is in the jump database. See the jump section for more information.

\** Fastback function: Each dot (.) after the first two dots means one more directory to go up. Thus, to go up four directories at once enter 5 dots: .....

\*** Once in the bookmark screen, just enter the ELN corresponding to the desired file/directory or its shortcut. See the bookmarks section.

\**** A directory should be pinned. See the pin a directory section.

## File Operations

| Operation | Command | Keybinding
| --- | --- | --- |
| Copy FILE1 to FILE2 | c FILE1 FILE2 | |
| Move FILE2 to FILE2 | m FILE1 FILE2 | |
| Delete FILE | r FILE | |
| Rename FILE1 into FILE2 | m FILE1 FILE2 | |
| Trash FILE(s) | t FILE(s) | |
| List trashed files | t | |
| Restore (undelete) trashed files | u |  Ctrl-Alt-u |
| Empty the trash can | t clear | |
| Remove FILE from trash | t del | |
| Archive/compress FILE(s) | ac FILE(s) | |
| Dearchive/decompress FILE | ad FILE | |
| Bulk rename FILE(s) | br FILE(s) | |
| Toggle executable bit from FILE(s) | te FILE(s) | |
| Export FILE(s) | exp FILE(s) | |
| Select FILE(s) | s FILE(s) | |
| Select all files in the current directory | s * .* | Alt-a |
| Deselect all selected files | ds * | Alt-d |
| Copy selected files into current directory | c sel | |
| Copy selected files into DIR | c sel DIR | Ctrl-Atl-v | 
| Move selected files into current directory | m sel | Ctrl-Alt-n |
| Move selected files into DIR | m sel DIR | |
| Remove selected files | r sel | Ctrl-Alt-d |
| Trash selected files | t sel | Ctrl-Alt-t | 
| Bulk rename selected files | br sel | Ctrl-Alt-r |
| Export selected files | exp sel | Ctrl-Alt-e |
| Archive selected files | ac sel | Ctrl-Alt-a |
| Open/change to last selected file | | Ctrl-Alt-g | |
| Bookmark last selected file | | Ctrl-Alt-b |

## Selection
Three commands are used to control files selection: `s` (short for `sel`), `ds` (short for `desel`), and `sb` (short for `selbox`).

The syntax of the `s` command is this:

`s, sel ELN/FILE ... n [[!]PATTERN] [-filetype] [:PATH]`

The `s` command allows you to send one or multiple elements (either files or directories) to the `Selection Box`. `sel` accepts individual elements, range of elements, say 1-6, filenames and paths, just as wildcards (globbing) and regular expressions. Example:

`s 1 4-10 ^r file* filename /path/to/filename`

Just as in the search function, it is also possible to further filter the list of matches indicating the desired filetype. For instance, 

`s ^ -d`

will select all directories in the current working directory. For available filetype filters consult the search function.

By default, the selection function operates on the current working directory. To select files in any other directory use the `:PATH` expression. For example, to select all regular files with a `.conf` extension in the `/etc` directory, the command would be:

s .*\.conf$ -r :/etc`

or using wildcards:

`s *.conf -r :/etc`

Just as in the case of the search function, inverse matching is supported for patterns, either wildcards or regular expressions. To invert or reverse the meaning and action of a pattern, just prepend an exclamation mark (!). E.g., to select all non-hidden regular files in the `Documents` directory, issue this command:

s !^. -r :Documents`

or, to select all directories in `/etc`, except those ending with ".d":

`s !*.d -d :/etc`

Glob and regular expressions could be used together. For example: `s ^[r|R].*d$ /etc/*.conf` will select all files starting with either 'r' or 'R' and ending with 'd' in the current working directory, plus all .conf files in the /etc directory. However, this use is discouraged if both patterns refer to the same directory, since the second one will probably override the result of the first one.

It is important to note that glob expressions are evaluated before regular expressions, in such a way that any pattern that could be understood by both kinds of pattern matching mechanisms will be evaluated first according to the former, that is, as a glob expression. For example, `.*`, as regular expression, should match all files. However, since glob expressions are evaluated first, it will only match hidden files. To select all files using a glob expression, try `.* *'`, or, with a regular expression: `^` or `(.*?)`. The keyboard shortcut `M-a` is also available to perform the same operation.

The Selection Box is accessible to different instances of the program, provided they use the same profile (see the profile command). By default, indeed, each profile keeps a private Selection Box, being thus not accessible to other profiles. You can nonetheless modify this behavior via the `ShareSelbox` option in the configuration file. If the `ShareSelbox` option is enabled, selected files are stored in `/tmp/clifm/username/.selbox`. Otherwise, `/tmp/clifm/username/.selbox_profilename` is used (this is the default).

To deselect selected files, use the `ds` command, or the `M-d` keyboard shortcut.

Use the `sb` command (or `Alt-s`) to show the elements currently contained in the `Selection Box`.

## Searching
