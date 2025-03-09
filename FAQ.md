# :books: Frequently Asked Questions

---

### Table of contents

- [Why **clifm**?](#why-clifm)
- [Numbers?](#large_blue_diamond-whats-the-meaning-of-those-numbers-in-the-interface)
- [Clear the screen](#large_blue_diamond---how-do-i-clear-the-screen)
- [Files creation](#large_blue_diamond-how-do-i-create-files)
- [Bookmarks](#large_blue_diamond-how-do-i-bookmark-a-directory)
- [Search/filter files](#large_blue_diamond-can-i-filter-files)
- [Files selection](#large_blue_diamond-how-do-i-select-files)
- [File tags](#large_blue_diamond-what-is-the-difference-between-selected-and-tagged-files)
- [Opening applications](#large_blue_diamond-how-do-i-change-opening-applications)
- [File/image previews](#large_blue_diamond-is-it-possible-to-preview-files)
- [Color schemes](#large_blue_diamond-how-do-i-change-the-color-scheme)
- [No colors](#large_blue_diamond-no-colors)
- [Aliases](#large_blue_diamond-how-do-i-import-my-aliases)
- [Keybindings for custom commands](#large_blue_diamond-keybindings-for-custom-commands)
- [The shell](#large_blue_diamond-how-do-i-run-with-a-different-shell)
- [Tips for Windows users](#large_blue_diamond-windows-tips)

---

### :large_blue_diamond: Why _clifm_?

People often asks how does **clifm** compare to other file managers. The answer is simple: it doesn't. And here's why.

**Clifm** is not so much about features (though it provides [quite a lot of them](https://github.com/leo-arch/clifm#heavy_check_mark-features)), but about design, about the way in which you interact with your filesystem.

Most terminal file managers out there (if not all) are built using the **TUI** design principles, much like `Midnight Commander` and `Ranger`. But **clifm** is built rather based on the **CLI** design principles: do not navigate through a big menu of files, but **just type it!**, exactly as you do in your shell, but easier and faster.

For this reason, **clifm** does not need to be better: **it's just different!** :wink: 

For more information see the [introductory section](https://github.com/leo-arch/clifm/wiki/Introduction#what-is-clifm) of our Wiki.

---

### :large_blue_diamond: What's the meaning of those numbers in the interface?

![interface](https://i.postimg.cc/Y0kjMF3g/interface-description.png)

**ELN**: It stands for `Entry List Number`. Each entry in the file list has its own number, which can be used as a _shortcut to corresponding file_. For example, to print file properties of the file whose ELN is `12` you can enter `p 12` (the actual filename will be suggested next to the ELN; press <kbd>Right</kbd> to accept the suggestion). In the same way, to change to a directory or to open a file (with the [default associated application](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener)) enter its ELN.

**Files counter**: The amount of files contained by a given directory

**Workspace indicator**: **Clifm** provides up to 8 workspaces, each with its own independent path. To switch workspaces use the [`ws` command](https://github.com/leo-arch/clifm/wiki/Introduction#ws). Example: `ws 2` (to switch to the second workspace). <kbd>Alt+[1-4]</kbd> is also available.

---

### :large_blue_diamond: How do I create files?

Files creation, for both regular files and directories, is performed by the [`n` (or `new`) command](https://github.com/leo-arch/clifm/wiki/Introduction/#n-new). A few examples:

| Command | Description |
| --- | --- |
| `n file` | Create an empty regular file named `file` |
| `n dir/` | Create a directory named `dir` <sup>1</sup> |
| `n file dir/` | Both of the above at once |

<sup>1</sup> If a filename ends with a slash, it is created as a directory, otherwise, as an empty regular file.

Parent directories are created automatically if they don't exist. For instance, if you run the command `n dir/file` on an empty directory, the directory `dir` will be automatically created before the regular file `file`.

---

### :large_blue_diamond: How do I clear the screen?

To clear the screen enter `rf` (`.` will also do the trick). You can also press <kbd>Enter</kbd> (on an empty line) or <kbd>Ctrl+l</kbd>.

---

### :large_blue_diamond: How do I bookmark a directory?

Use the [`bm` command](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks) as follows: `bm add FILENAME BOOKMARK_NAME`, say

```sh
bm add important_dir/ dir
```

in which case the directory `important_dir` will be bookmarked as `dir`. Then you can access your bookmark either as follows:

```sh
bm dir
# or
b:dir
```

Note that you can operate on your bookmarks as if there where any other file. For example, to select the bookmark named `dir` use the [`s` command](https://github.com/leo-arch/clifm/wiki/Introduction#s-sel):

```
s b:dir
```

To list available bookmarks enter `bm` or type `b:<TAB>` (or `bm <TAB>`).

For more information consult the [bookmarks section](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks). 

---

### :large_blue_diamond: Can I filter files?

Absolutely. You can filter files by **name**, **MIME type**, and **file type**. A few easy examples:

| Command | Description |
| --- | --- |
| `=<TAB>` | List all file types in the current directory |
| `=l<TAB>` | List all symbolic links in the current directory |
| `@<TAB>` | List all MIME types in the current directory |
| `@image<TAB>` | List all files whose MIME type matches `image` in the current directory |
| `*.pdf<TAB>` | List all filenames ending with `.pdf` |
| `/file*` | Print a list of all filenames starting with `file` in the current directory |

For more information consult the [file filters](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters) and the [files search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching) sections.

---

### :large_blue_diamond: How do I select files?

Easy. Just use the [`s` command](https://github.com/leo-arch/clifm/wiki/Introduction#s-sel). Examples:

| Command | Description |
| --- | --- |
| `s *.c` | Select files with `.c` extension |
| `s 1-12` | Select files whose ELNs are 1 through 12 (the first 12 files) |
| `s t:pdf` | Select all files tagged as `pdf` |
| `s *.c 1-12 t:pdf` | All of the above at once |

List selected files as follows: enter `sb` or type `s:<TAB>`.

To deselect files use the [`ds` command](https://github.com/leo-arch/clifm/wiki/Introduction#ds-desel): `ds *` to deselect all files, or `ds <TAB>` to deselect selectively.

To operate on selected files use the `sel` or `s:` keywords. For example: `p s:` to print file properties of all selected files. Type `s:<TAB>` to operate on selected files selectively.

See the [files selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) page for more information.

---

### :large_blue_diamond: What is the difference between selected and tagged files?

Both selected and tagged files are marks set on files. However, and unlike selection, when you tag a file you place it under a specific category (or tag), say, `docs`, `important`, or `work` (you can create as many tags as you like, and you can place as many files as you want under any of these tags).

A few basic tag operations:

| Command | Description |
| --- | --- |
| `tag new test` | Create a new (empty) tag named `test` |
| `tag add *.xlsx :docs` | Tag all spreadsheet files as `docs` (the tag will be created if it doesn't exist) |
| `t:docs<TAB>` (or `tag list docs`) |  List all files tagged as `docs` |
| `p t:docs` | Print properties of all files tagged as `docs` |
| `p t:work<TAB>` | Selectively print properties of files tagged as `work` |
| `tag untag :docs <TAB>` | Selectively untag files tagged as `docs` |
| `tag del work` | Delete the tag `work` (i.e. untag all files tagged as `work` and remove the tag itself) |

For more information consult the [tagging files](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files) section.

---

### :large_blue_diamond: How do I change opening applications?

Let's say you want to open PDF files with Okular. The procedure is quite straightforward:

1. Open the Mimelist file, where opening applications are defined: `mm edit` (or <kbd>F6</kbd>).
2. Search for the PDF section and place Okular as the first opening application: `X:.*/pdf$:okular;...`

For more information see the [file opener](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener) section.

---

### :large_blue_diamond: How do I change the color scheme?
> Contributed by [theRoboxx](https://github.com/theRoboxx)

Either via the command line (`--color-scheme=NAME`), permanent via the **`ColorScheme`** option in the [main configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file), or temporary for preview purposes using the [cs command](https://github.com/leo-arch/clifm/wiki/Introduction#cs-colorschemes), for instance,
```
cs mytheme
```
Enter `cs` (or `cs <TAB>`) to get a list of available color schemes.
 
By default, **clifm** ships several themes, though more can be found in our [colors repository](https://github.com/leo-arch/clifm-colors).

For more details and custom theming visit the [wiki](https://github.com/leo-arch/clifm/wiki/Customization#theming).

---

### :large_blue_diamond: No colors

If the current terminal is not recognized, or it does not report color support, **clifm** will not use any color. To force the use of colors, set **$CLIFM_FORCE_COLOR** to the desired value (`8`, `16`, `256`, `truecolor` or `24bit`). For example, to force the use of a 256-color palette:

```sh
CLIFM_FORCE_COLOR=256 clifm 
```
**Note**: Prior to version 1.24.4, 8 colors are used, regardless of the value **$CLIFM_FORCE_COLOR** is set to.

---

### :large_blue_diamond: How do I import my aliases?

Use the [alias import](https://github.com/leo-arch/clifm/wiki/Customization#3-importing-aliases) command. Example:

```sh
alias import ~/.bashrc
```
See the [aliases section](https://github.com/leo-arch/clifm/wiki/Customization#aliases) for more details.

---

### :large_blue_diamond: Is it possible to preview files?

Yes. If running in [fzf-mode](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion) (default if `fzf` is installed):

1. Use the [view command](https://github.com/leo-arch/clifm/wiki/Introduction#view): enter `view` or press <kbd>Alt+-</kbd>.
2. You can also press <kbd>TAB</kbd> to browse files in the current directory, including previews.

For image previews consult the [image previews](https://github.com/leo-arch/clifm/wiki/Advanced#d-getting-image-previews-with-the-shotgun) section.

---

### :large_blue_diamond: How do I run with a different shell?

External commands are executed using an actual shell, say `/bin/bash`. By default, **clifm** will check the **SHELL** environment variable, and, if not set, the `passwd` database, looking for the default shell of the current user. However, you can force **clifm** to use whatever shell you like using the **CLIFM_SHELL** environment variable. For example:

```sh
CLIFM_SHELL="/bin/zsh" clifm
```

**Note**: Bear in mind that only shells defined in `/etc/shells` are allowed.

---

### :large_blue_diamond: Keybindings for custom commands

Consult the [keybindings section](https://github.com/leo-arch/clifm/wiki/Customization#keybindings-for-plugins).

---

### :large_blue_diamond: Windows Tips

Windows' users who compiled **clifm** under Cygwin or MinGW might be confronted with a few challenges.

1. **Clifm** requires some **external tooling**, such as `find`, `fzf`, `cp`, `rm`, `ln`, and `sh`. But `find` might be a problem here, since Windows provides its own version (`find.exe`), a rather primitive tool compared to the Unix version. Now, because the path to this `find.exe` is set quite at the beginning of the **PATH** environment variable, we need to set a path to the Unix version before it, so that the Unix version will be found before the Windows version when calling this program:

   **a)** Create a directory, say `c:\usr\clifm\utils`.\
   **b)** Place a symbolic link here (named `find.exe`) pointing to the Unix `find` implementation (probably prvided by Cygwin or MSYS).\
   **c)** Modify your **PATH** environment variable as follows: `PATH=c:\usr\clifm\utils;%PATH%`

**Note**: Keep in mind that this **PATH** variable will be inherited by all child processes executed by **clifm**.

2. Creating **symbolic links** depends on most Windows machines on a [local security policy which must be switched on manually](https://superuser.com/questions/104845/permission-to-make-symbolic-links-in-windows-7). At least the MSYS implementation of `ln` (a program to create symbolic links) requires an environment variable (**MSYS**) to be set in order to work properly, that is, to unlock the Unix-like behavior:

```
MSYS="winsymlinks:native"
```

3. For some purposes, like displaying different sections of the manual page (via <kbd>F1</kbd>, <kbd>F2</kbd>, and <kbd>F3</kbd>), **clifm** uses an **external pager**, like `more`, `less`, or `bat`. Set your preferred pager in the **PAGER** environment variable as follows:

```
PAGER=bat
```

Keep in mind that this application name must be found in the `PATH` variable. See the point 1 above.

4. Some Windows terminal emulators do not play nice with **bold fonts**, used by default by **clifm** to display directory names, among other things. Now, if your terminal emulator does not properly support bold fonts, this might lead to readability issues. In this case, it is better to tell **clifm** to disable bold fonts altogether via the `--no-bold` command line switch:

```
clifm.exe --no-bold %1 %2 %3 %4 %5 %6 %7 %8 %9
```

5. In the same vein, **clifm** makes use of **colors** with a sophisticated shading algorithm. Now, since some Windows terminal emulators (like `ConEmu` and derivatives) are not able to handle some of these colors properly, we recommend rather using `mintty` and `wt` (the Windows Terminal) to avoid these color problems.

It might quite convenient to implement all of the above tips using a batch file, say `clifm.bat`, with this content:

```
@echo off
set PATH=c:\usr\clifm\utils;%PATH%
set PAGER=bat
set MSYS="winsymlinks:native"
c:\path\to\clifm.exe --no-bold %1 %2 %3 %4 %5 %6 %7 %8 %9
```
Now run `clifm.bat` instead of `clifm.exe` and you are done.

Thanks to [@muellerto](https://github.com/muellerto) for compiling this useful list.

---

:woman_shrugging: The answer you're looking for isn't here? Please [request it to be added to this FAQ page](https://github.com/leo-arch/clifm/issues/207).
