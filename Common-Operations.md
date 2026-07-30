# Common Operations

## Table of contents
* [ELNs](#elns)
* [Navigation](#navigation)
* [Opening files](#opening-files)
* [Basic file operations](#file-operations)
* [Trashing files](#trashing-files)
* [Selecting files](#selection)
* [Tagging files](#tagging-files)
* [Searching files](#searching)
* [Bookmarks](#bookmarks)
* [File details](#file-details)
* [Basic usage examples](#basic-usage-examples)

---

## ELNs

The expression `ELN` is crucial for **clifm**.<sup>1</sup> It stands for `Entry List Number` and could be used for any operation involving filenames in the current directory. For example, given the following list of files:

<p align="center"><img src="https://i.postimg.cc/zfZrsrpH/elns.png" /></p>

we see that the ELN corresponding to the `Documents` directory is `5`. So, we can change to this directory either using its filename or its ELN: `Documents` or just `5`. Tab completion is available to automatically expand a given ELN into its corresponding filename (minimizing thus the chances of inadvertently operating on the wrong file).

Entering `Documents` is thus equivalent to entering just `5`: both will `cd` to the `Documents` directory.

Of course, any file operation (be it internal or external) can be used instead. For example:

```sh
s5
```
to select the directory

```sh
r5
```
to remove the directory

**NOTE**: In the case of internal commands, ELNs could be written **fused** to the command name, as in this case (`s5` indeed is equivalent to `s 5`). However, this does not apply to external commands.

or, using now a shell command:

```sh
diff 5 6
```
to compare two files, in this case the `Documents` and `Downloads` directories.

**ELN ranges** are also supported:

```sh
s 1-5 9-12
```

to select all files from 1 through 5 and from 9 through 12. Or,

```sh
file 3-7
```

to run **file**(1) over files from 3 through 7.

The second field of the range can be omitted (since version 1.15.11), in which case the ELN of the last listed filename is assumed. For example, provided there are 100 listed files, `s25-` will select files from 25 through 100 (this command is equivalent to `s25-100`).

Since ranges, just as ELNs, can be a bit tricky, tab completion is available to make sure that this particular range actually includes the desired filenames (e.g., `s 1-7`<TAB>). Bear in mind that tab completion does not work for fused parameters.

<sup>1</sup> As far as I know, the first file manager to implement this notion of `ELN` (though not called as such), was [nffm](https://github.com/mariostg/nffm). The project is sadly no longer maintained.

---

### Completions and suggestions
For filenames, ELNs, and ELN ranges, **tab completion** is available. The procedure is as straightforward as well known:

`5` -> <kbd>TAB</kbd> -> `Documents`

`Doc` -> <kbd>TAB</kbd> -> `Documents`

If the **auto-suggestions** system is enabled, `Documents` will be automatically printed (by default in an underlined cyan color) next to the current input string _as you type_. If the typed string refers to a filename, the suggestion will just complete the input string. When it comes to ELNs (like the `5` above), the filename corresponding to this ELN will be printed as follows:

```sh
5_ > Documents
```

where the underscore represents the current cursor position.

To accept the given suggestion, press <kbd>Right</kbd> or <kbd>Ctrl+f</kbd>: the text typed so far will be automatically replaced by the corresponding suggestion.

For more information about the suggestions system, consult the [suggestions page](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions).

---

## Navigation

By default, and unlike the **ls**(1) shell command, **clifm** lists files automatically for each entered directory (a feature know as `autols`). To disable this function, run **clifm** with the `-O,--no-autols` option or set `AutoLs` to `false` in the configuration file (<kbd>F10</kbd>).<sup>1</sup>

| Action | Command | Keybinding
|---|---|---|
| Change directory to `DIR` | `DIR` / `ELN` | |
| Change to `HOME` | `cd` / `~` | <kbd>Alt+e</kbd> / <kbd>Home</kbd> |
| Change to / | `/` | <kbd>Alt+r</kbd> |
| Go back | `b` | <kbd>Shift+Left</kbd> / <kbd>Alt+j</kbd> |
| Go forward | `f` | <kbd>Shift+Right</kbd> / <kbd>Alt+k</kbd> | 
| Switch workspaces | `ws[1-8]` | <kbd>Alt+[1-4]</kbd> |
| Reprint files in current directory | `rf` / `.` | <kbd>Enter</kbd> / <kbd>Ctrl+r</kbd> |
| Change to the parent directory | `..` | <kbd>Shift+up</kbd> / <kbd>Alt+u</kbd> |
| Change to any parent directory | `bd <TAB>` | |
| Jump to /some/deep/directory<sup>2</sup> | `j so dir` |
| Go up 2 directories<sup>3</sup> | `...` | |
| Bookmarks<sup>2</sup> | `bm` | <kbd>Alt+b</kbd> |
| Change to pinned directory<sup>5</sup> | `,` | |
| Change to mountpoint | `mp` | <kbd>Alt+m</kbd> |
| Change to first visited directory | | <kbd>Ctrl+Alt+j</kbd> |
| Change to last visited directory | | <kbd>Ctrl+Alt+k</kbd> |
| Print directory history | `bh` / `fh` | <kbd>Alt+h</kbd> |

**NOTES**

<sup>1</sup> In the last years there have been some projects aimed at implementing an `autols` function on regular shells. See [auto-ls.fish](https://github.com/mattmc3/auto-ls.fish), [autols](https://github.com/ayosec/autols), and [auto-ls](https://github.com/desyncr/auto-ls). \
<sup>2</sup> Only provided that `/some/deep/directory` has been already visited and is in the jump database. See the [jump section](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroos-frecency-algorithm) for more information. \
<sup>3</sup> [Fastback function](https://github.com/leo-arch/clifm/wiki/Introduction#fastback): Each dot (`.`) after the first two dots means one more directory to go up. Thus, to go up four directories at once enter 5 dots: `.....` (the corresponding target will be suggested) \
<sup>4</sup> Once in the bookmark screen, enter the ELN corresponding to the desired file/directory or its shortcut. See the [bookmarks  section](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks). \
<sup>5</sup> A directory must be already pinned. See the [pin command](https://github.com/leo-arch/clifm/wiki/Introduction#pin).

---

## Opening files

There are several ways to open files:

1. Automatically, via _Lira_ (**clifm**'s builtin file opener). Type in the name of the file or its ELN and the file will be automatically opened using the application associated to its filename or MIME type:

```sh
myfile # or just 12 (provided 12 is myfile's ELN)
```

> [!NOTE]
> Since version 1.27.5, multiple files can be opened at the same time. For example, `1-10` or `*.jpg`.
> Bear in mind that files will only be opened provided they share the same opening application (you can check this using the `mm info` command). If the command refuses to open the files, you can specify the opening application by prepending/appending its name (e.g., `imv 1-10` or `1-10 imv`).

You can run `mm info` on any file to know what application would be used to open the file. Example output:

```sh
Name:       video.mp4 (source: fast-magic)
MIME type: video/mp4
Open:       ffplay (match: MIME type)
```

> [!NOTE]
> `(source: fast-magic)` means that the source of this specific MIME type is `fast-magic`. For more information about how MIME types are identified, consult the [MIME types section](https://github.com/leo-arch/clifm/wiki/Specifics#a-note-about-mime-types).\
> `(match: MIME type)` means that the associated application has been selected matching the file's MIME type (instead of its filename, in which case `(match: Name)` would be displayed).

_Lira_ can be customized to use whatever application you prefer to open your files. For more information consult the [File opener](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener) section.

2. As usual, the filename preceded by the application name (plus parameters):

```sh
nano myfile
```

Note: `myfile nano` also works.

3. You can also use the [open-with function](https://github.com/leo-arch/clifm/wiki/Introduction#ow) to get a list of possible applications to open your file:

```sh
ow myfile <TAB>
```

---

## File Operations

**NB**: Whenever files and/or directories in the current directory are involved, they can be replaced by the corresponding [ELN](#elns). So, supposing the ELN for `myfile` is `12`, `p myfile` works the same as `p 12` (`p12`, without space, works as well). \
The URI file scheme for local filesystems is also supported. For example, `file:///etc/hosts` amounts to this: `/etc/hosts`.

| Operation | Command | Keybinding
| --- | --- | --- |
| Create `FILE(s)` and/or `DIR(s)`<sup>1</sup> | `n FILE... DIR/...` | <kbd>Alt+n</kbd> |
| Open `FILE`<sup>2</sup> | `FILE` | |
| Copy `FILE1` to `FILE2` | `c FILE1 FILE2`<sup>3</sup> | |
| Copy `FILE` to a remote location | `cr FILE`<sup>3</sup> <sup>4</sup> | |
| Move `FILE1` to `FILE2` | `m FILE1 FILE2`<sup>3</sup> | |
| Delete `FILE(s)` | `r FILE...`<sup>3</sup> | |
| Rename `FILE1` to `FILE2` | `m FILE1 FILE2` | |
| Symlink `FILE2` to `FILE1` | `l FILE1 FILE2` | |
| Trash `FILE`(s) | `t FILE...` | |
| List trashed files | `t` | |
| Restore trashed files to their original location | `u` |  <kbd>Ctrl+Alt+u</kbd> |
| Empty the trash can | `t clear` | |
| Remove `FILE` from trash | `t del` | |
| Interactively change permissions of `FILE...` | `pc FILE...` |
| Interactively change ownership of `FILE...` | `oc FILE...` |
| Duplicate `FILE(s)` | `d FILE...` | |
| Archive/compress `FILE(s)` | `ac FILE...` | |
| Dearchive/decompress `FILE` | `ad FILE`<sup>5</sup> | |
| Bulk rename `FILE(s)` | `br FILE...` | |
| Toggle executable bit on `FILE...` | `te FILE...` | |
| Export `FILE(s)` | `exp FILE...` | |
| Select `FILE(s)` | `s FILE...` | |
| Select all files in the current directory | `s * .*` / `s ^` | <kbd>Alt+a</kbd> |
| Deselect all selected files | `ds *` | <kbd>Alt+d</kbd> |
| Copy selected files to current directory | `c sel` | <kbd>Ctrl+Atl+v</kbd> |
| Copy selected files to `DIR` | `c sel DIR` | | 
| Move selected files to the current directory | `m sel` | <kbd>Ctrl+Alt+n</kbd> |
| Move selected files to `DIR` | `m sel DIR` | |
| Remove selected files | `r sel` | <kbd>Ctrl+Alt+d</kbd> |
| Trash selected files | `t sel` | <kbd>Ctrl+Alt+t</kbd> | 
| Bulk rename selected files | `br sel` | <kbd>Ctrl+Alt+r</kbd> |
| Export selected files | `exp sel` | <kbd>Ctrl+Alt+e</kbd> |
| Archive selected files | `ac sel` | <kbd>Ctrl+Alt+a</kbd> |
| Open/change to last selected file | | <kbd>Ctrl+Alt+g</kbd> | |
| Bookmark last selected file | | <kbd>Ctrl+Alt+b</kbd> |

<sup>1</sup> [File templates](https://github.com/leo-arch/clifm/wiki/Introduction#n-new) are supported (regular files only).

<sup>2</sup> For more information consult the [Opening files](#opening-files) section above.

<sup>3</sup> For more information about these commands consult the corresponding [description page](https://github.com/leo-arch/clifm/wiki/Introduction#c-m-md-r).

<sup>4</sup> `cr` is the invocation name (action name) of the [`cprm`](https://github.com/leo-arch/clifm/blob/master/plugins/cprm.sh) [plugin](https://github.com/leo-arch/clifm/wiki/Advanced#plugins). Enter `cr --help` for more information. Remote locations need to be configured first (`cr --edit`).

<sup>5</sup> `ad` can also [decompress ZIP-based files](https://github.com/leo-arch/clifm/wiki/Advanced/#2-dearchiving), such as `.odt`, `.docx`, `.kra`, `.epub`, etc.

---

## Trashing files
**Clifm** implements a built-in and [FreeDesktop compliant](https://specifications.freedesktop.org/trash-spec/trashspec-latest.html) trash system.

Only two commands are involved: [t (standing for `trash`)](https://github.com/leo-arch/clifm/wiki/Introduction#t-trash) and [u (or `untrash`)](https://github.com/leo-arch/clifm/wiki/Introduction#u-untrash).

| Action | Command |
| --- | --- |
| Trash `FILE`(s)<sup>1</sup> | `t FILE(s)`. E.g.: `t 1 file2 *.txt sel` |
| List trashed files | `t` |
| Permanently remove some trashed files<sup>2</sup> | `t del` | 
| Restore all trashed files | <kbd>Ctrl+Alt+u</kbd> |
| Restore some trashed files<sup>3</sup> | `u`
| Empty the trash can | `t empty` |

**<sup>1<sup>** The Trash directory is `$XDG_DATA_HOME/Trash`, falling back to `$HOME/.local/share/Trash`. To set an alternative trash directory use the `-T,--trash-dir` command line option. \
**<sup>2<sup>** The user will be presented with a screen to chose files to be removed from the trash can. Tab completion is also available: `t del <TAB>` \
**<sup>3<sup>** The user will be presented with a screen to chose files to be restored to their original location. Tab completion is also available: `u <TAB>`

> [!NOTE]
> In order to prevent accidental deletions, the [remove command (`r`)](https://github.com/leo-arch/clifm/wiki/Introduction#c-l-e-edit-m-md-r) can be instructed to always trash files instead of removing them. To achieve this use the `--trash-as-rm` command line option or the `TrashAsRm` option in the configuration file.

## Selection

### 1. General concepts

Three commands are used to control file selections: 

| Command | Description |
| --- |--- |
| `s` / `sel` | Select files |
| `ds` / `desel` | Deselect files (see the [deselecting files](#22-deselecting-files) section below) |
`sb` / `selbox` | List selected files |

#### Selecting files

The `s` command is used to select files (send them to the `Selection Box`). \
The syntax of this command is as follows:

```sh
s, sel FILE... [(!)PATTERN] [-(d|f|l|s|p|b|c|r|R)] [:PATH]
```

In its most basic form, selection is performed by simply specifying the desired files:

```sh
s file1 file2
```

`s` accepts not only individual files, but also ranges of files, just as wildcards and regular expressions. For example:

```sh
s 1 4-10 ^r file* filename /path/to/filename
```

To deselect files, use the [`ds` command](#22-deselecting-files).

To list currently selected files, use the [`sb` command](https://github.com/leo-arch/clifm/wiki/Introduction#sb-selbox) (or press <kbd>Alt+s</kbd>).

> [!NOTE]
> Once a file is selected, and provided it is located in the current directory, the corresponding filename will be marked with an asterisk (colored according to the value of `li` in the color scheme file - by default bold green), at the left of the filename (and at the right of its ELN).
>
> Bear in mind that selected files are tracked using device and inode numbers, obtained via **stat**(2). But since in [light mode](https://github.com/leo-arch/clifm/wiki/Specifics#light-mode) all calls to this function are avoided for performance reasons, tracking selected files is not possible_.

> [!TIP]
> Glob and regular expressions can be used together. For example:
>
> ```sh
> s ^[r|R].*d$ /etc/*.conf
> ```
>
> will select all files starting with either `r` or `R` and ending with `d` in the current working directory, plus all `.conf` files in the `/etc` directory. However, this use is discouraged if both patterns refer to the same directory, since the second one might override the result of the first one.
>
> It is important to note that **glob expressions are evaluated before regular expressions**, in such a way that any pattern that could be understood by both kinds of pattern matching mechanisms will be evaluated first according to the former, that is, as a glob expression. For example, `.*`, as regular expression, should match all files. However, since glob expressions are evaluated first, it will only match hidden files (files starting with a dot). To select all files using a glob expression, try `.* *`, or, with a regular expression: `^` or `(.*?)`. The keyboard shortcut <kbd>Alt+a</kbd> is also available to perform the same operation.

> [!TIP]
> The Selection Box is accessible to different instances of the program, provided they run under the same profile (see the [profiles section](https://github.com/leo-arch/clifm/wiki/Specifics#profiles)). By default, indeed, each profile keeps a **private** Selection Box, being thus not accessible to other profiles.
>
> You can nonetheless modify this behavior using the `ShareSelbox` option in the configuration file (or the `--share-selbox` command-line switch). If `ShareSelbox` is enabled, selected files are stored in `~/.config/clifm/selbox.clifm`. Otherwise, the corresponding profiles directory is used instead: `~/.config/clifm/profiles/PROFILE/selbox.clifm` (this is the default).

#### Further filtering the selection

Selections can be further filtered by indicating the desired file type. For instance, 

```sh
s ^ -d
```

will select all **directories** (`-d`) in the current directory, just as

```sh
s ^ -l :~
```

will select all symbolic links in the home directory.


> [!NOTE]
> For available file-type filters consult the [search section](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching).

#### Specifying the starting directory

By default, the selection function operates on the current directory. To select files in any other directory, use the `:PATH` expression. For example, to select all regular files with a `.conf` extension in the `/etc` directory, the command would be:

```sh
s *.conf -f :/etc
```

Of course, the same can be done as follows:

```sh
s /etc/*.conf -f
```

#### Inverse matching

Inverse matching is supported for patterns, either wildcards or regular expressions. To invert or reverse the meaning and action of a pattern, prepend an exclamation mark (`!`). E.g., to select all non-hidden regular files in the `Documents` directory, issue this command:

```sh
s !^\. -f :Documents
```

or, to select all directories in `/etc`, except those ending with ".d":

```sh
s !*.d -d :/etc
```

#### Toggling the selection

To invert or toggle selections **in the current directory**, use the `-i/--invert` option (or press <kbd>Shift+Tab</kbd>).

> [!NOTE]
> Selected files not falling under the current directory are not affected. This option is available since version 1.26.4 (and `-i` since 1.28.5).

#### Recursive selection

To perform a **recursive selection**, use the `-r` parameter as follows:

```sh
s *.pdf -r
```

To start the selection from a specific directory, specify it as a second parameter: `s *.pdf -r dir/` (if no directory is specified, the current directory is assumed). Also, to use a regular expression instead of wildcards, use the `-R` parameter (e.g., `s ^d.*s$ -R`). 

> [!NOTE]
> Bear in mind that when using recursive selection, file-type filtering and inverse selection is not supported. Also, only a single pattern is allowed.

### 2. Operating on selected files
<p align="center"><img src="https://i.postimg.cc/TwdZxYb1/sel.gif"></p>

In order to operate on selected files the `sel` keyword is used: indeed, `sel` amounts to `all selected files`. In this way, you can use the `sel` keyword with any command, be it internal or external. For example:

```sh
r sel
```
to remove _all_ selected files

or

```sh
ls -l sel
```
to print the properties of _all_ selected files

**Note**: If there is a file named `sel` in the current directory, use `./sel` to distinguish it from the `sel` keyword. For example, enter `p ./sel` to tell **clifm** that you want to get the properties of the file named `sel` rather than the properties of the currently selected files.

The `s:` construct can also be used in place of `sel`. For example, `r s:` to remove all selected files.

#### 2.1 Operating on _specific_ selected files

If using tab completion in fzf mode, you can operate _specific_ selected files as follows: 

```sh
CMD sel<TAB>
```

The `s:` construct can be used as well. For example,

```sh
CMD s:<TAB>
```

Unlike the `sel` keyword, however, this construct can be used as first word (i.e. it does not need to be preceded by a command). For example, to list all selected files type

```
s:<TAB>
```

The list of selected files will be displayed. Choose one or more of them (use <kbd>TAB</kbd> to mark entries) to operate only on those specific files. For example, to print the file properties of some specific selected files: `p sel<TAB>`, select the files you want via <kbd>TAB</kbd>, press <kbd>Enter</kbd> or <kbd>Right</kbd> (marked files will be inserted into the command line), and the press <kbd>Enter</kbd> to run the command, as usual.

The [fzfsel plugin](https://github.com/leo-arch/clifm/blob/master/plugins/fzfsel.sh) (invoked via the `*` action name) can be used as well:

```sh
* ls -l
```

The user will be prompted to mark some selected files (you need to install `FZF` first), which then will be passed as parameters to the corresponding command, in this case `ls -l`.

If you need to specify a specific position for marked selected files in your command, use the `%f` placeholder as follows:

```sh
* cp %f /misc/docs
```

Marked selected files will be inserted in the place of `%f`. If `%f` is not specified, marked files will be inserted at the end of your command.

#### 2.2 Deselecting files
There are several ways of deselecting files, all of them involving the `ds` command:

**a**. Enter `ds`: you'll be prompted to select files to be deselected. To deselect all selected files at once, enter `ds *` or press <kbd>Alt+d</kbd>.

**b**. Type `ds <TAB>`: if running in FZF mode, you'll see the list of currently selected files. Mark (using the <kbd>TAB</kbd> key) those files to be deselected and then press <kbd>Enter</kbd>.

**c**. Via the `fzfdesel` plugin, bound by default to the `**` action. To invoke this plugin, enter `**`. Here you can fuzzy search/filter  selected files and easily mark those you want for deselection. You can mark individual files, all of them, just as invert the current selection. Once done, press <kbd>Enter</kbd>.

**NOTE**: Given the flexibility of `fzfdesel`, you might want to replace the `ds` command by this plugin. To do so, edit the configuration file (<kbd>F10</kbd> or `edit`) and create the corresponding alias:

```sh
ds='**'
```

---

## Tagging files

`Etiqueta` is **clifm**'s built-in files tagging system

#### 1. How _Etiqueta_ works?

File tags are created via symbolic links using a specific directory under the user's profile: `${XDG_CONFIG_DIR:-/home/USER/.config}/clifm/profiles/USER/tags`.

Every time a new tag is created, a new directory named as the tag itself is created in the `tags` directory. Tagged files are just symbolic links (named as the absolute path to the target file and replacing slashes by colons) to the actual files created in the appropriate directory. For example, if you tag `~/myfile.txt` as `work`, a symbolic link to `~/myfile.txt`, named `home:USER:myfile.txt` will be created in `tags/work`.

**NOTE**: `Etiqueta` itself takes care of expanding these symlinks, so that you, as a user, should not worry at all about this colons notation.

#### 2. Handling file tags

`tag` is the main `Etiqueta` command and is used to handle file tags. Its syntax is as follows:

```
tag [add, del, list, list-full, merge, new, rename, untag] [FILE]... [[:]TAG]
```

**NOTE**: the `:TAG` notation is used for commands taking both file and tag names, for example, `tag add FILES(s) :TAG ...`, to tag files, and `tag untag :TAG file1 file2`, to untag files. Otherwise, `TAG` is used (without the leading colon). For example: `tag new docs`, to create a new tag named `docs`, or `tag del png`, to delete the tag named `png`.

Both short and long formats can be used:

| Short format | Long format | Description |
| --- | --- | --- |
| `ta` | `tag add` | Tag files | 
| `td` | `tag del` | Delete tag(s) |
| `tl` | `tag list` | List tags or tagged files |
| `tm` | `tag rename` | Rename tag |
| `tn` | `tag new` | Create new tag(s) |
| `tu` | `tag untag` | Untag file(s) |
| `ty` | `tag merge` | Merge two tags |

#### 3. Usage examples

| Short format | Long format | Description |
| --- | --- | --- |
| `tl` \| `t:<TAB>` | `tag list` | List available tags |
| - | `tag list-full` | List available tags and all tagged files |
| `tl work` \| `t:work<TAB>` | `tag list work` | List files tagged as `work` |
| `tl file.txt` | `tag list file.txt` | List tags applied to the file `file.txt` |
| `tn dogs cats` | `tag new dogs cats` | Create two empty tags: `dogs` and `cats`  |
| `ta *.png :images :png` | `tag add *.png :images :png` | Tag all PNG files in the current directory as both `images` and `png`<sup>1</sup> <sup>2</sup> |
| `ta sel :special` | `tag add sel :special` | Tag all selected files as `special` |
| `tm documents docs` | `tag rename documents docs` | Rename the tag `documents` as `docs` |
| `ty png images` | `tag merge png images` | Merge the tag `png` into `images`<sup>3</sup> |
| `td images` | `tag del images` | Remove the tag `images` (untag all files tagged as `images` and remove the tag itself) |
| `tu :work file1 image.png dir2` | `tag untag :work file1 image.png dir2` | Untag a few files from the `work` tag<sup>4</sup> |

<sup>1</sup> Tags are created if they do not exist. \
<sup>2</sup> Since `add` is the default action, it can be omitted: `tag *.png :images :png`. \
<sup>3</sup> All files tagged as `png` will be now tagged as `images`, and the `png` tag will be removed. \
<sup>4</sup> Tab completion is available to complete tagged files. If using the FZF mode, multiple files can be selected using <kbd>TAB</kbd>.

#### 4. Operating on tagged files

Tag expressions, that is, the `t:TAG` construct, are used to operate on tagged files via any command, be it internal or external. A few examples: 

| Command | Description |
| --- | --- |
| `t:<TAB>` | List available tags (multi-selection is allowed - FZF mode only) |
| `p t:docs` | Print properties of all files tagged as `docs` |
| `r t:images` | Remove all files tagged as `images` |
| `stat t:work t:docs` | Run **stat**(1) over all files tagged as `work` and all files tagged as `docs` |

#### 4.1 Operating on _specific_ tagged files

**NOTE**: This feature, as always when multi-selection is involved, is only available when tab completion mode is set to `fzf`. See the [Tab completion page](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion).

You may not want to operate on _all_ files tagged as some specific tag, say `work`, but rather on _some_ of them only. Tab completion is used to achieve this aim.

Let's suppose you have a tag named `work` which contains ten tagged files, but you need to operate (say, print the file properties) only on two of them, say, `work1.odt` and `work2.odt`:

```sh
p t:work<TAB>
```     
The list of files tagged as `work` will be displayed via FZF. Now mark the two files you need using <kbd>TAB</kbd>, press <kbd>Enter</kbd> or <kbd>Right</kbd>, and the absolute path to both files will be inserted into the command line. So, `p t:work` will be replaced by `p /path/to/work1.odt /path/to/work2.odt`.

---

## Searching

<p align="center"><img src="https://i.postimg.cc/KYFW7vJf/search.gif"></p>

Files searching is performed in **clifm** using the slash character (`/`). The general usage of the search function is as follows:

```sh
/PATTERN [-filetype] [-r] [DIR]
```

Type `/` followed by a glob or regular (or extended regular) expression, and **clifm** will list all matches in the current working directory. For example, both

```sh
/*.pdf
```

and
```sh
/.*\.pdf$
```

will list all PDF files in the current directory, the former using wildcards, and the latter a regular expression.

Bear in mind that search patterns (if containing metacharacters) are evaluated first as glob expressions, and then, if no matches are found, as regular expressions.

Expressions containing no pattern metacharacter are automatically transformed into a regular expression: `/.*EXP.*`. For example, `/test` becomes `/.*test.*`.<sup>1</sup>

By default, regular expressions (and thereby expressions containing no metacharacter) are case insensitive (glob expressions, by contrast, are always case sensitive). However, you can enable case sensitive search via the `CaseSensitiveSearch` option in the configuration file. 

To search for files in any directory other than the current one, specify the directory name as a further argument. This argument (DIR) could be an absolute path, a relative path, or an ELN. For example, 

```sh
/^A 7
```

will search for all files starting with 'A' in the directory corresponding to the ELN 7, while

```sh
/*.conf /etc
```

will list all `.conf` files in the directory `/etc`. 

The result of the search could be further filtered by specifying a filter type:

| Filter | Meaning |
| --- | --- |
| `-d` | directory |
| `-f` | regular file |
| `-l` | symlink |
| `-s` | socket |
| `-p` | FIFO/pipe |
| `-b` | block device |
| `-c` | character device |
| `-O` | door (Solaris) |
| `-P` | port (Solaris) |

For example:

```sh
/[.-].*d$ -d Documents/
```

will list all directories containing a dot or a dash and ending with `d` in the directory named `Documents`.

The quick search function also supports invert search: prepend the exclamation mark (`!`) to negate a given search pattern. For example:

```sh
/!.*s$ -d /etc
```

will match all directories in `/etc` **NOT** ending with `s`, just as `/!D*` will match all files in the current directory **NOT** starting with `D`.

To perform a **recursive search** use the `-r` parameter, and, optionally, a starting path (`DIR`). The search will be performed using **find**(1) as follows: `find DIR -name PATTERN`. If no search path is provided, the search is executed starting in the current directory.
Otherwise, the search starts in `DIR`.

<sup>1</sup> **Clifm** provides three search strategies: glob-only, regex-only, and glob-regex (default). Set the desired search strategy via the `SearchStrategy` option in the configuration file.

### Search patterns history

Type `/*<TAB>` to list previously used search patterns.

---

## File details

### Long/detail view mode

<p align="center"><img src="https://i.postimg.cc/MHrbftNB/clifm-long-view.png"></p>

By default, **clifm** lists only filenames. To toggle detail or long view mode press <kbd>Alt+l</kbd> or use the [`ll` command](https://github.com/leo-arch/clifm/wiki/Introduction#ll-lv). The output is quite similar to that of the `ls -l` shell command, though it does not depends on [ls(1)](https://www.man7.org/linux/man-pages/man1/ls.1.html) at all.

Available fields are:
1. Filename
2. File counter (for directories)
3. File inode
4. File allocated blocks (since 1.17.10)
5. Number of hard links (since 1.17.3)
6. File permissions
7. User/group IDs
8. File size
9. Time stamp<sup>1</sup>

<sup>1</sup> To set a custom time format see the [Time style](#time-styles) section below.

Exception made of the filename field, which is always displayed, the remaining fields can be toggled on/off and sorted anyway you like using the `PropFields` option in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc), or `--prop-fields=FORMAT` in the command line. This option takes a string of at most 9 characters specifying fields to be displayed and the displaying order. These characters are:

| Character | Description |
| --- | --- |
| `f` | Files counter (for directories) |
| `B` | File allocated blocks<sup>1</sup> |
| `d` | File inode number |
| `l` | Number of hard links<sup>1</sup> |
| `p`\|`n` | File permissions: either symbolic (`p`) or numeric/octal (`n`) notation |
| `i`\|`I` | User/group IDs: either as numbers (`i`) or as names (`I`) |
| `G` | Don't print groups (requires `i\|I`)<sup>1</sup> |
| `a`\|`b`\|`m`\|`c` | Time stamp: last `a`ccess, `b`irth, `m`odification, or status `c`hange time<sup>1</sup> |
| `s`\|`S` | File size: either in human readable form (`s`) or in bytes (`S`)<sup>2</sup> <sup>3</sup> <sup>4</sup> |
| `x` | Extended attributes/capabilities/ACLs (marked as `@`) (requires `p\|n`)<sup>5</sup> |

For example, to display all of these fields (with symbolic permissions, numeric IDs, modification time, and size in bytes):

```sh
PropFields="fBdlpimSx"
```

or, if you prefer to list only file permissions (numeric) and file size (human readable):

```sh
PropFields="ns"
```

Use a single dash to disable all fields (except for filename):

```sh
PropFields="-"
```

The default value is `"xfpIsm"`.

**The order of these characters** (exception made of `x` and `G`) **defines the order in which fields will be printed on the screen**. For example, if you want file sizes first: `sxfpIm`.

The space between fields (by default 1) can be doubled by setting the `PropFieldsGap` option in the configuration file to `2`.

<sup>1</sup> The `b`, `l`, and `G` switches are available since version `1.17.3`, and `B` since `1.17.10`.

<sup>2</sup> The file's size is affected by the `--si` (powers of 1000 instead of 1024), `--physical-size` (disk usage instead of used bytes), and `--total-size` command line flags (see the [command line flags section](https://github.com/leo-arch/clifm/wiki/Introduction#command-line-options)).  The [`fz` command](https://github.com/leo-arch/clifm/wiki/Introduction#fz) can also be used to toggle total-size on/off on the fly.

<sup>3</sup> If total-size is enabled, a red colored size prefix (B, K, M, and so on) (an exclamation mark (!) before `1.17.8`) means that an error occurred while reading a subdirectory (for example, due to insufficient permissions), so sizes may not be accurate.

<sup>4</sup> Since `1.17.8`: If running with `--si` (powers of 1000 instead of 1024), human sizes in the order of the kilobyte are printed using `k` (lowercase) as prefix (instead of `K`, uppercase).

<sup>5</sup> To list extended attributes and their values use the [`p` command](https://github.com/leo-arch/clifm/wiki/Introduction#p-prop): `p FILE`. This feature is available on Linux only.

### Time styles

By default, timestamps in long view are printed as follows:

| Format | Description
| --- | --- |
| `+%b %e %H:%M` | Less than 6 months: abbreviated month name, day of the month (decimal number), plus hours and minutes |
| `+%b %e  %Y` | Older: abbreviated month name, day of the month (decimal number), and year (four digits) |

To set a custom time style you can use (in this order of precedence):

* `--time-style` in the command line.
* `TimeStyle` in the configuration file.
* The **TIME_STYLE** environment variable (or **CLIFM_TIME_STYLE**).

Valid styles (for all the three cases) are: **default**, **relative**, **iso**, **long-iso**, **full-iso**, and **+FORMAT** (FORMAT is interpreted like in [**strftime**(3)](https://linux.die.net/man/3/strftime)). A few examples:

* `clifm --time-style=full-iso`
* `TimeStyle="+%Y-%m-%d %H:%M:%S"`
* `TIME_STYLE=relative clifm`

**Note**: Color shades are used by default to print timestamps and file sizes. Consult the [Colors page](https://github.com/leo-arch/clifm/wiki/Customization#shades) for information on how to customize these colors.

This feature is available since version 1.11. If upgrading from a previous version, you need to update you default color scheme file as follows:

1. Compile/install the latest version.
2. Delete you default color scheme file (`~/.config/clifm/colors/default.clifm`).
3. Restart **clifm**. A new, updated color scheme file will be created automatically.

Or, just unset the color codes `dd` and `dz` (solid colors for timestamps and file sizes respectively) in the `InterfaceColors` section of the color scheme file (`cs edit` or <kbd>F8</kbd>), in which case the default color shades will be used.

### More details?

To get more detailed information about one or more files properties, use the `p` command (short for `prop`). For example:

```sh
p5 10
```

to get information about those files whose ELNs are 5 and 10. The output format is based on the output of the [stat(1)](https://www.man7.org/linux/man-pages/man1/stat.1.html) shell command, but, again, it is completely independent from it.

In the case of directories, you can use the `pp` command to include the total directory size as well. For example:

```sh
pp5
```

Note that, unlike `p`, `pp` always follows symbolic links.

**Note**: An exclamation mark (`!`) before sizes means that an error occurred while reading a subdirectory (for example, due to insufficient permissions), so sizes may not be accurate.

---

## Bookmarks

<p align="center"><img src="https://i.postimg.cc/D0WpfWwv/bookmark.gif" /></p>

`bm` (short for `bookmarks`) is the command used to manage user bookmarks.

A bookmark consists of two elements:

| Element | Description | Status |
| --- | --- | --- |
| Path | The bookmarked file (both directories and regular files can be bookmarked) | Required |
| Name | The bookmark name | Required |

For example, the following line, as stored in the bookmarks file (`$XDG_CONFIG_HOME/clifm/profiles/NAME/bookmarks.clifm`), defines a bookmark pointing to `/media/mount`  named `mnt`:

```
mnt:/media/mount
```

Bookmark names can be used to access your bookmarks. See below. \
**Note**: Bear in mind that `a`, `d`, `e`, `add`, `del`, and `edit` are reserved bookmark keywords and cannot be used as bookmark names.

Bookmarks can be managed either from the command line of from the bookmarks screen.

### 1. The command line

The general syntax for the bookmarks command is as follows:

```sh
bm, bookmarks [a, add FILENAME NAME] [d, del NAME] [edit [APP]]
```

You can list, access, create, delete, and edit bookmarks from the command line as follows:

| Command | Description |
| --- | --- |
| `bm <TAB>` | List available bookmarks (only _names_ are listed, not shortcuts) |
| `bm add /media/mount mnt` | Bookmark the directory `/media/mount` as `mnt` |
| `bm mnt` | Change to/open the bookmark named `mnt` |
| `bm del mnt` | Delete the bookmark named `mnt`<sup>1</sup> |
| `bm edit` | Edit the bookmarks file |

<sup>1</sup> Enter `bm del <TAB>` to get the list of available bookmark names.

**Note**: `a`, `d`, and `e` can be used as shortcuts for the `add`, `del`, and `edit` arguments respectively.

### 2. The bookmarks screen

With no argument, `bm` opens the bookmarks screen (<kbd>Alt+b</kbd> is also available). Here you can cd to the desired bookmark by entering either its ELN, shortcut, or name.

In this screen you can also add, remove or edit your bookmarks by entering `e` to edit the bookmarks file (<kbd>F11</kbd> is available as well), which is simply a list of lines with this format:

```sh
name:path
```

For example:

```sh
docs:/home/user/documents
```

Edit here your bookmarks to your liking (either name or path can be edited).

To delete a bookmark, remove the corresponding line from the bookmarks file.

**Note**: A handy use for the bookmarks function is to create bookmarks using short names, which will be later easily accessible via tab completion and the [suggestions system](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions).

**NOTE**: If you are a Ranger or a Midnight Commander user, you can import bookmarks using the [bm_import.sh](https://github.com/leo-arch/clifm/blob/master/plugins/bm_import.sh) plugin, bound by default to the `bmi` action. Just run `bmi BOOKMARKS_FILE` (usually `~/.local/share/ranger/bookmarks` for Ranger and `~/.config/mc/hotlist` for Midnight Commander).

### Operating on specific bookmarks

Via the `b:` construct you can operate on one or more specific bookmarks as you normally do on any other file.

List available bookmarks:

```
b:<TAB>
```

Change to the bookmark named `mybm`:

```
b:mybm
```

**Note**: If unsure about where a bookmark points to, use <kbd>TAB</kbd> as follows: `b:NAME<TAB>`, in this case, `b:mybm<TAB>`.

Print the file properties of multiple bookmarks (multi-selection is allowed):

```sh
p b:<TAB>
```

**Note**: The `b:` construct can be used multiple times in the same command. For example:

```sh
s b:bm1 b:bm2 b:bm3
```

to select those bookmarks named `bm1`, `bm2`, and `bm3`.

Or, if you prefer to operate on _all bookmarks at once_:

```sh
p b:
```

---

## Basic usage examples

If looking for information about some specific command, take a look at the [complete list of commands](https://github.com/leo-arch/clifm/wiki/Introduction#list-of-commands). \
Help for all internal commands is available via the `-h` or `--help` options. \
You can also make use of help topics: type `help <TAB>` to get the list of available topics.

A few important tips before starting:

**1)** ELN is one of the key notions of **clifm**. `ELN` amounts to `Entry List Number`, that is, the number at the left of each listed filename that can be used in place of the corresponding filename. Consult the [ELN](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns) and the [interface](https://github.com/leo-arch/clifm/wiki/Introduction#interface) sections for more details. **Any shell command, just as internal commands, can make use of ELNs**. For example: `diff 1 2`.

**2)** Always try <kbd>TAB</kbd>: [Tab completion](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions) is available for many things.

**3)** Pay attention to **clifm**'s `suggestions`: whenever a possible completion/expansion is available, `Gemini` (the [auto-suggestions system](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions)) will print it next to the current cursor position: if that is what you want, press <kbd>Right</kbd> or <kbd>Ctrl+f</kbd> to accept the suggestion: the text typed so far will be automatically replaced by the given suggestion. Otherwise, the suggestion will be ignored. You can disable suggestions via the `--no-suggestions` command line option or setting `Suggestions` to `false`in the configuration file (enter `config` or press <kbd>F10</kbd>). 

### Navigation
| Command | Full description | Brief description |
| --- | --- | --- |
| `/etc` | [Change directory](https://github.com/leo-arch/clifm/wiki/Introduction#filedir) | Change the current directory to `/etc`. The `cd` command could be used as well: `cd /etc`. |
| `5` | [Change directory](https://github.com/leo-arch/clifm/wiki/Introduction#filedir) | Change to the directory whose **ELN** is `5`. **TIP**: Press <kbd>TAB</kbd> (or just pay attention to the auto-suggestion) to make sure `5` is the directory you want: `5<TAB>`. |
| `bm net` | [Bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks) | Change to the bookmark named `net` (the same can be achieved via `b:net`). You can also press <kbd>Alt+b</kbd> to open the bookmarks screen and select your bookmark from here. `bm <TAB>` / `b:<TAB>` can also be used to list available bookmarks. |
| `j <TAB>` | [Kangaroo](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-jo-je) | Navigate through the list of visited directories<sup>1</sup>. |
| `j xproj` | [Kangaroo](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-jo-je) | The `j` command allows you to fuzzy jump to already visited directories. In this example, jump to `~/media/data/docs/work/mike/xproject`, provided this directory has been already visited (that is, it is in the [jump database](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroo-frecency-algorithm)). For more accuracy you can try `j mike xproj`. Tab completion and suggestions are available for this command to make the search easier. For example, `j xproj<TAB>` will list all directories in the jump database matching the given query, in this case, `xproj`. |
| `..` / <kbd>Shift+Up</kbd> / <kbd>Alt+u</kbd> | | Change to the parent directory. |
| `...` | [Fastback function](https://github.com/leo-arch/clifm/wiki/Introduction#fastback-function) | Each subsequent dot after the first two dots will be understood as an extra `/..`. In this case, we change to the parent directory of the current parent directory. Tab completion and suggestions are available. |
| `bd <TAB>` | [Backdir function](https://github.com/leo-arch/clifm/wiki/Introduction#bd) | Quickly change to any parent directory. |
| `b` / <kbd>Shift+left</kbd> / <kbd>Alt+j</kbd> | [Back](https://github.com/leo-arch/clifm/wiki/Introduction#b-back) / [Forth](https://github.com/leo-arch/clifm/wiki/Introduction#f-forth) | Go back in the directory history list (the previously visited directory). **NOTE**: Enter `f`, or press <kbd>Shift+right</kbd> or <kbd>Alt+k</kbd> to go forth in the directory history list. |
| `ws2` / <kbd>Alt+2</kbd> | [Workspaces](https://github.com/leo-arch/clifm/wiki/Specifics#workspaces) | Switch to the second workspace. To go back to the first workspace, enter `ws1` or press <kbd>Alt+1</kbd>. |
| `mp` | | Change to a mountpoint. |
| `pin dir` | | Pin the directory named `dir`. |
| `,` | | Change to the pinned directory. |
| `/*.png<TAB>` | [File filters](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters) | Quickly list all PDF files in the current directory. |
| `=x<TAB>` | [File filters](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters) | Quickly list all executable files in the current directory. |
| `@gzip<TAB>` | [File filters](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters) | Quickly list all files in the current directory whose MIME type includes "gzip". |
| `view` / <kbd>Alt+-</kbd> | [File previews](https://github.com/leo-arch/clifm/wiki/Advanced#files-preview) | Preview files in the current directory (depends on `fzf`). File previews are also available for [tab completion](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion-with-file-previews). |
| `pg` / <kbd>Alt+0</kbd> | [Files pager](https://github.com/leo-arch/clifm/wiki/Introduction#pg-pager) | Run MAS, the files pager, on the current directory. |

<sup>1</sup> Take a look at the [`dh` command](https://github.com/leo-arch/clifm/wiki/Introduction#dh) as well.

### File operations
| Command | Full description | Brief description |
| --- | --- | --- |
| `myfile.txt` | [Open files](https://github.com/leo-arch/clifm/wiki/Introduction#filedir) | Open `myfile.txt`. The default associated application will be used to open the file. See the [file opener section](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener) and the [`mm` command](https://github.com/leo-arch/clifm/wiki/Introduction#mm-mime) to manage default opening applications. The [`open` command](https://github.com/leo-arch/clifm/wiki/Introduction#o-open) could be used as well: `o myfile.txt`. |
| `12` | [Open files](https://github.com/leo-arch/clifm/wiki/Introduction#filedir) | Open the file whose ELN is 12. **TIP**: Press <kbd>TAB</kbd> (or just pay attention to the auto-suggestion) to make sure `12` is the file you want: `12<TAB>`. Use the ampersand character to open the file in the background: `12&`. |
| `n myfile` | [Create files](https://github.com/leo-arch/clifm/wiki/Introduction#n-new) | Create a new file named `myfile`. Since **clifm** is integrated into the system shell, you can also use any of the commands you usually use to create new files. For example: `touch myfile`. |
| `n mydir/` / `md mydir` | [Create files](https://github.com/leo-arch/clifm/wiki/Introduction#n-new) | Create a new directory named `mydir` (note the ending slash in the `n` command). You can also use [mkdir(1)](https://www.man7.org/linux/man-pages/man1/mkdir.1.html). |
| `n mydir/ && mydir` | | Create a directory named `mydir` and cd to it at once (provided the first operation was successful). If the second command does not depend on the success of the first, use the semicolon instead: `cmd1; cmd2`. |
| `/*.png` / `/.*png$` | [Files search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching) | Search for files ending with `.png` in the current directory (both wildcards and regular expressions are supported). To just search for files containing `query` in their names, issue `/query`. |
| `s *.c :my_project/` | [Files selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) | Select all C files in the directory `my_project/`. If `:dir` is omitted, the query is made in the current directory. |
| `s /media/*<TAB>` | [Files selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) and [Wildcards expansion](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions) | Interactively select files in the directory `/media` using wildcards expansion (non-standard tab completion mode only, i.e., `fzf`, `fnf`, or `smenu`). |
| `s 1-4 8 19-26` | [Files selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) | Select multiple files in the current directory by ELN. `s <TAB>` is also allowed. |
| `sb` / <kbd>Alt+s</kbd> | [Files selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) | List currently selected files. |
| `ds` | [Files selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) | Deselect a few files. Use `ds *` or <kbd>Alt+d</kbd> to deselect all files at once. |
| `bm` / <kbd>Alt+b</kbd> | [Bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks) | Open the bookmarks screen. Here you can select the desired bookmark by entering the corresponding ELN, shortcut, or name.<sup>1</sup> You can also specify the desired bookmark in the command line as follows: `bm NAME`, where `NAME` is a bookmark name (tab completion is available: `bm <TAB>`). |
| `bm add mydir/ md` | [Bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks) | Bookmark the directory named `mydir/` as `md`. Regular files can also be bookmarked. To delete a bookmark run `bm del NAME` or `bm del <TAB>` to select the bookmark name to be deleted<sup>1</sup>. |
| `ta *.pdf :mypdfs` | [Tagging files](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files) | Tag all PDF files in the current directory as `mypdfs`. |
| `p t:mypdfs` | [Tagging files](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files) | Print the file properties of all files tagged as `mypdfs`. |
| `c sel` | [Copy files](https://github.com/leo-arch/clifm/wiki/Introduction#c-l-e-edit-m-md-r) | Copy selected files to the current directory (since version 1.9.9 `s:` works exactly as `sel`: `c s:`). |
| `c 34 file_copy` | [Copy files](https://github.com/leo-arch/clifm/wiki/Introduction#c-l-e-edit-m-md-r) | Create a copy (named `file_copy`) of the file whose ELN is `34`. You can also use the [`d` command](https://github.com/leo-arch/clifm/wiki/Introduction#d-dup) to duplicate a file. |
| `m 45 3` | [Move/rename files](https://github.com/leo-arch/clifm/wiki/Introduction#c-l-e-edit-m-md-r) | Move the file whose ELN is `45` to the directory whose ELN is `3`. To rename the file issue `m 45`: a secondary prompt will be displayed to edit the filename inline. `m 45 NEW_NAME` is also allowed. |
| `r sel mydir 27` | [Remove files](https://github.com/leo-arch/clifm/wiki/Introduction#c-l-e-edit-m-md-r) | Remove all selected files, plus the directory named `mydir` and the file whose ELN is `27`. To remove files in bulk via a text editor use the [`rr` command](https://github.com/leo-arch/clifm/wiki/Introduction#rr). |
| `t 12-18` | [Trashing files](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files) | Send the files whose ELNs are `12` through `18` to the trash can. |
| `t del` | [Trashing files](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files) | Select trashed files and remove them permanently. You can also use <kbd>TAB</kbd> (`t del <TAB>`) to get the complete list of trashed files, select a few, and then remove all of them from the trash can. |
| `t empty` | [Trashing files](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files) | Empty the trash can |
| `u` | [Trashing files](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files) | Restore trashed to their original location. Hit <kbd>TAB</kbd> to get the list of trashed files: `u <TAB>`. |
| `p4` | [File properties](https://github.com/leo-arch/clifm/wiki/Introduction#p-prop) | Print file properties of the file whose ELN is `4`. To include recursive directory sizes, use the `pp` command: `pp4`. |
| `oc file.txt` | [File ownership](https://github.com/leo-arch/clifm/wiki/Introduction#oc) | Interactively change ownership of `file.txt`. |
| `pc file.txt` | [File permissions](https://github.com/leo-arch/clifm/wiki/Introduction#pc) | Interactively change permissions of `file.txt`. To just change the executable bit of a file, you can use the [`te` command](https://github.com/leo-arch/clifm/wiki/Introduction#te): `te4`. |

<sup>1</sup> You can also enter `bm edit` or press <kbd>F11</kbd> to open the bookmarks file and manually add/remove/edit the desired bookmark.

### Misc
| Command | Full description | Brief description |
| --- | --- | --- |
| `rf` / <kbd>Enter</kbd> / <kbd>Ctrl+l</kbd> | | Clear/refresh the screen. |
| `ll` / <kbd>Alt+l</kbd> | [File details](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-details) | Toggle detail/long view mode on/off. |
| `hh` / <kbd>Alt+.</kbd> | | Toggle hidden files on/off. |
| `config` / <kbd>F10</kbd> | [Configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#files) | View and/or edit the main configuration file. |
| <kbd>Alt+Tab</kbd> | [Usage analyzer](https://github.com/leo-arch/clifm/wiki/Specifics#disk-usage-analyzer) | Toggle the disk usage analyzer mode. |
| `pf set test` | [Profiles](https://github.com/leo-arch/clifm/wiki/Specifics#profiles) | Change to the profile named `test`. If the profile does not exist, it will be created. |
| `st size rev` | [Sort files](https://github.com/leo-arch/clifm/wiki/Introduction#st-sort) | Sort the current list of files by size in reverse order. You can use <kbd>Alt+z</kbd> and <kbd>Alt+x</kbd> to quickly switch the sort order. | 
| `actions` | [Plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins) | List available actions/plugins. |
| `icons on` | [Icons](https://github.com/leo-arch/clifm/wiki/Advanced/#icons-smirk) | Enable icons. |
| `q` | [Quit](https://github.com/leo-arch/clifm/wiki/Introduction#q-quit-exit-q) | I'm tired, quit. |

**Note**: If you experience any problem with the default keybindings, consult the [Keybindings issues](https://github.com/leo-arch/clifm/wiki/Introduction/#keybindings-issues) section.

For more advanced use cases see the [Common operations](https://github.com/leo-arch/clifm/wiki/Common-Operations#common-operations) and the [Advanced tricks](https://github.com/leo-arch/clifm/wiki/Advanced#advanced-tricks) pages.
