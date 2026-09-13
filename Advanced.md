# Advanced tricks

<p align="center"><img src="https://i.postimg.cc/WbMyGCZ7/img-viewer.png"></p>
<h3 align="center">The <i>img_viewer</i> plugin in action</h3>

## Table of contents
* [Plugins](#plugins)
* [File previews](#files-preview)
* [Git integration](#git-integration)
* [Icons](#icons-smirk)
* [Archives](#archives)
* [Bulk operations](#bulk-operations)
* [File filters](#files-filters)
* [Virtual directories](#virtual-directories)
* [Wildcards and REGEX](#wildcards-and-regex)
* [Multiple instances](#multiple-instances)
* [CD on quit](#cd-on-quit)
* [File picker](#file-picker)
* [File lister (ls-mode)](#file-lister-ls-mode)
* [stat(1) replacement](#stat1-replacement)
* [Subshell notification](#subshell-notification)
* [Send files to Android device](#send-files-to-android-device)
* [cp/mv with a progress bar](#cpmv-with-a-progress-bar)

---

## Plugins

### A. Description

Plugins are shell scripts or programs (written in any language) able to add, extend or improve **clifm** functionalities. Plugins are found in `DATADIR/clifm/plugins` (usually `/usr/local/share/clifm/plugins` or `/usr/share/clifm/plugins`).

You can copy these plugins to the local plugins directory (`$XDG_CONFIG_HOME/clifm/plugins`) and modify them to fit your needs. The local plugins directory takes precedence over the system-wide one. Of course, you can also write new plugins, in which case you can [create a pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) to share your cool creations. See below the [writing plugins](#c-writing-plugins) section.

Plugins are linked to action names via a [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/actions.clifm): you only need to enter the action name to execute the plugin (see the table below).

**NOTE**: When running in [stealth mode](https://github.com/leo-arch/clifm/wiki/Specifics#stealth-mode), since no configuration file is read, plugins are disabled.

| Plugin | Default action name | Brief description | Dependencies |
| --- | --- | --- | --- |
| [batch_copy.sh](https://github.com/leo-arch/clifm/tree/master/plugins/batch_copy.sh) | `bcp` | Copy multiple files and/or directories to multiple files and/or directories at once |
| [batch_create.sh](https://github.com/leo-arch/clifm/tree/master/plugins/batch_create.sh) | `bn` | Create multiple files and/or directories at once |
| [bm_import.sh](https://github.com/leo-arch/clifm/tree/master/plugins/bm_import.sh) | `bmi` | Import bookmarks from either Ranger or Midnight Commander |
| [clip.sh](https://github.com/leo-arch/clifm/tree/master/plugins/clip.sh) | `clip` | Send/get files from the primary clipboard | xclip or xsel (X: Linux - BSD), wl-copy/wl-paste (Wayland: Linux - BSD), clipboard (Haiku), clip (Cygwin), pbcopy/pbget (macOS), termux-clipboard-set/termux-clipboard-get (Termux), [clipboard](https://github.com/Slackadays/Clipboard) (cross-platform) |
| [colors.sh](https://github.com/leo-arch/clifm/tree/master/plugins/colors.sh) | | Check your terminal color capabilities | |
| [cprm.sh](https://github.com/leo-arch/clifm/tree/master/plugins/cprm.sh)<sup>1</sup> | `cr` | Copy a file or directory to a remote location | [fzf](https://github.com/junegunn/fzf), and one of these: **scp**(1), [ffsend](https://github.com/timvisee/ffsend), or [croc](https://github.com/schollz/croc) |
| [disk_analyzer.sh](https://github.com/leo-arch/clifm/tree/master/plugins/disk_analyzer.sh) | `da` | Navigate the filesystem with FZF and print (sub)directories size via `du(1)` | du, [fzf](https://github.com/junegunn/fzf) |
| [dragondrop.sh](https://github.com/leo-arch/clifm/tree/master/plugins/dragondrop.sh) | `dragon` | Drag and drop files | [dragon](https://github.com/mwh/dragon) or dragon-drag-and-drop |
| [fdups.sh](https://github.com/leo-arch/clifm/tree/master/plugins/fdups.sh) | `fdups` | Find and remove duplicate files | find, md5sum, sort, uniq, xargs, sed, stat |
| [finder.sh](https://github.com/leo-arch/clifm/tree/master/plugins/finder.sh) | `+` | Fuzzy files finder | [fzf](https://github.com/junegunn/fzf) or [rofi](https://github.com/davatorium/rofi) |
| [git_status.sh](https://github.com/leo-arch/clifm/tree/master/plugins/git_status.sh) | | Print current git repository status | git |
| [fzcd.sh](https://github.com/leo-arch/clifm/tree/master/plugins/fzcd.sh) | `_` | Fuzzy directory changer | [fzf](https://github.com/junegunn/fzf) |
| [fzfdesel.sh](https://github.com/leo-arch/clifm/tree/master/plugins/fzfdesel.sh) | `**` | Deselect selected files | [fzf](https://github.com/junegunn/fzf) |
| [fzfhist.sh](https://github.com/leo-arch/clifm/tree/master/plugins/fzfhist.sh) | `h` | Fuzzy command history navigation | [fzf](https://github.com/junegunn/fzf) |
| [fzfnav.sh](https://github.com/leo-arch/clifm/tree/master/plugins/fzfnav.sh) | `-` | Navigate the filesystem (with files preview capability) | [fzf](https://github.com/junegunn/fzf). For the list of dependencies of the files preview function see the [files preview section](https://github.com/leo-arch/clifm/wiki/Advanced#files-preview) |
| [fzfsel.sh](https://github.com/leo-arch/clifm/tree/master/plugins/fzfsel.sh) | `*` | Fuzzy select files (includes flat or branch view) | [fzf](https://github.com/junegunn/fzf), find |
| [ihelp.sh](https://github.com/leo-arch/clifm/tree/master/plugins/ihelp.sh) | `ih` | Interactive manpage navigation | [fzf](https://github.com/junegunn/fzf) or [rofi](https://github.com/davatorium/rofi) |
| [img_viewer.sh](https://github.com/leo-arch/clifm/tree/master/plugins/img_viewer.sh) | `i` | View images as thumbnails | [sxiv](https://github.com/muennich/sxiv), feh or [lsix](https://github.com/hackerb9/lsix) |
| [jumper.sh](https://github.com/leo-arch/clifm/tree/master/plugins/jumper.sh) | `++` | Fuzzy directory jumper | [fzf](https://github.com/junegunn/fzf) or [rofi](https://github.com/davatorium/rofi) |
| [decrypt.sh](https://github.com/leo-arch/clifm/tree/master/plugins/decrypt.sh) | `kd` | Decrypt a GnuPG encrypted file (usually encrypted via the [encryption plugin](https://github.com/leo-arch/clifm/tree/master/plugins/encrypt.sh) (see below)) | gpg, tar, sed, grep |
| [encrypt.sh](https://github.com/leo-arch/clifm/tree/master/plugins/encrypt.sh) | `ke` | Encrypt files/dirs using GnuPG | gpg, tar, sed, [fzf](https://github.com/junegunn/fzf), awk, xargs |
| [mime_list.sh](https://github.com/leo-arch/clifm/tree/master/plugins/mime_list.sh) | `ml` | List files by MIME type | |
| [music_player.sh](https://github.com/leo-arch/clifm/tree/master/plugins/music_player.sh) | `music` | Reproduce music playlists | mplayer |
| [pager.sh](https://github.com/leo-arch/clifm/blob/master/plugins/pager.sh) | `gg` | Pipe the current list of files through a pager (**PAGER** or `less`) | less, column |
| [pdf_viewer.sh](https://github.com/leo-arch/clifm/tree/master/plugins/pdf_viewer.sh) | `ptot` | View PDF files as text | [pdftotext](https://github.com/jalan/pdftotext) |
| [rgfind.sh](https://github.com/leo-arch/clifm/tree/master/plugins/rgfind.sh) | `//` | Recursively search files by content | [fzf](https://github.com/junegunn/fzf) and [ripgrep](https://github.com/BurntSushi/ripgrep) |
| [update.sh](https://github.com/leo-arch/clifm/tree/master/plugins/update.sh) | `update` | Check for **clifm** updates | |
| [vid_viewer.sh](https://github.com/leo-arch/clifm/tree/master/plugins/vid_viewer.sh) | `vid` | View video thumbnails | [ffmpegthumbnailer](https://github.com/dirkvdb/ffmpegthumbnailer) |
| [virtualize.sh](https://github.com/leo-arch/clifm/tree/master/plugins/virtualize.sh) | `vt` | Create a virtual directory for a set of files | [More information](https://github.com/leo-arch/clifm/wiki/Advanced#2-the-virtualization-plugin) | 
| [wallpapper_setter.sh](https://github.com/leo-arch/clifm/tree/master/plugins/wallpaper_setter.sh) | `wall` | Set image as wallpaper | feh, xloadimage, hsetroot, or nitrogen (for X), [swww](https://github.com/Horus645/swww) or swaybg (Wayland) |
| [xclip.sh](https://github.com/leo-arch/clifm/blob/master/plugins/xclip.sh) | `kclip` | Copy the current line buffer to the clipboard via custom keybinding. See the plugin file itself for usage instructions. | [clipboard](https://github.com/Slackadays/Clipboard), wl-copy, xclip, xsel, pbcopy, termux-clipboard-set, clipboard, or clip |

To run a plugin, say `pager.sh`, you only need to enter its corresponding action name, in this case, `gg`. To list available plugins and associated action names run the [`actions` command](https://github.com/leo-arch/clifm/wiki/Introduction#actions).

**NOTE**: All plugins provide a `-h,--help` parameter for a brief usage description.

**NOTE 2**: Whereas some distributions have a packaged version of `fzf`, it could be a bit outdated. Since some options were renamed and/or modified in newer releases, this might cause some plugins not to work. It is recommended thereby to install the latest version directly from the Github repository by downloading the [executable tarball](https://github.com/junegunn/fzf/releases), decompressing it, and copying the executable file somewhere in your `PATH` (e.g., `/usr/local/bin`).

<sup>1</sup> Consult the [Send files to Android device](#send-files-to-android-device) section for details.

<!---
<sup>2</sup> The `kbgen` plugin is a C program, and as such needs to be compiled first. Go to the plugins directory and compile as follows:

```sh
gcc -o kbgen kbgen.c -lcurses
```
Depending on your system settings, you might need to replace `-lcurses` by `-lncurses`.

If running on Haiku, first install `ncurses6_devel` and then compile the program:

```sh
pkgman install ncurses6_devel
gcc -o kbgen kbgen.c -lncurses
```

This will produce the `kbgen` binary file necessary to run the plugin.
<br />
-->

### B. Keybindings for plugins

**Clifm** provides 16 customizable keybindings for custom plugins. The procedure for setting a keybinding for a plugin is the following:

**1)** Copy your plugin to the plugins directory (or use any of the plugins already in there). Do not forget to make it executable (you can use the [`te` command](https://github.com/leo-arch/clifm/wiki/Introduction#te)).

**2)** Link `pluginx` (where `x` is the plugin number [1-16]) to your plugin using the `actions edit` command. For example: 

```
plugin1=myplugin.sh
```

3) Set a keybinding for `pluginx` using the `kb edit` command. For instance: 

```
plugin1:\C-o
```

In this way, <kbd>Ctrl+o</kbd> will now execute `myplugin.sh`.
<br />

### C. Writing plugins

Though the above plugins are provided at installation time, you can write your owns as you like, with any language you like, and for whatever goal you want. Writing plugins is generally quite easy, but your mileage may vary depending on what you are trying to achieve. A good place to start is examining the provided [plugins](https://github.com/leo-arch/clifm/tree/master/plugins) and reading the `actions` command description, just as the [Environment](https://github.com/leo-arch/clifm/wiki/Specifics#environment) and [Files](https://github.com/leo-arch/clifm/wiki/Specifics#files) sections.

(Since `1.20.4`) When running a plugin, and as a way to assist the plugins writer, **clifm** exports status information via environment variables. For example, **CLIFM_LONG_VIEW** is set to `1` if currently running in long view. For the complete list of exported values consult the [Environment section](https://github.com/leo-arch/clifm/wiki/Specifics#environment). For a concrete usage example take a look at [this discussion](https://github.com/leo-arch/clifm/discussions/302).

A convenient [helper script](https://github.com/leo-arch/clifm/blob/master/plugins/plugins-helper) is provided to get a consistent look across all plugins, specially those running FZF. Edit this file is you want to change the way FZF plugins look. This helper script is located in `DATADIR/clifm/plugins/plugins-helper`, but it will be overridden by `XDG_CONFIG_HOME/clifm/plugins/plugins-helper` if found. The location of this file is set by **clifm** itself in the **CLIFM_PLUGINS_HELPER** environment variable to be used by plugins. Source the file and use any of the functions and variables provided by it to write a new FZF plugin: 

```sh
# Source our plugins helper
if [ -z "$CLIFM_PLUGINS_HELPER" ] || ! [ -f "$CLIFM_PLUGINS_HELPER" ]; then
	printf "clifm: Unable to find plugins-helper file\n" >&2
	exit 1
fi
# shellcheck source=/dev/null
. "$CLIFM_PLUGINS_HELPER"
```

**NOTE**: If you want to send a pull request with some of your plugins, make sure it is free of errors and warnings (running `shellcheck`) and 100% POSIX compliant. Portability matters.

### D. General description of the plugins system

**1)** Plugins and **clifm** communicate via [environment variables](https://github.com/leo-arch/clifm/wiki/Specifics#environment). Once the value of these variables is known, almost any other value could be obtained from here: almost everything in **clifm** is stored in the corresponding profile directory.

**2)** Plugins talk to **clifm** mainly via a pipe specifically created for this purpose. The path to this pipe can be found in the **CLIFM_BUS** environment variable.

A plugin can write to this pipe, which, after the plugin's execution, will be immediately read (and then deleted) by **clifm**. After reading this pipe, if not empty, **clifm** could take two possible actions:

**a)** If the content of the pipe is a directory, it will change to that directory (as if `cd DIR` were executed from within **clifm** itself).

**b)** Else, this content will be taken as a command (just as any command executed in **clifm** itself) and executed as such. For example: `s *` to select all non-hidden files in the current directory.

Example:

```sh
echo "/tmp" > "$CLIFM_BUS"
```
tells **clifm** to change the current directory to `/tmp`


```sh
echo "s *.png" > "$CLIFM_BUS"
```
instructs **clifm** to select all files in the current directory ending with ".png"

The pipe (`CLIFM_BUS`) is deleted immediately after the execution of its content and recreated before running any other plugin.

Plugins can also talk to **clifm** by editing or modifying **clifm** files. For example, to select some files, append those files to `CLIFM_SELFILE` (or delete this file to deselect all files):

```sh
printf "%s" "$files" > "$CLIFM_SELFILE"
```

or
```sh
rm "$CLIFM_SELFILE"
```

---

## Files preview

**Clifm** provides two file preview methods:

**1**. Internally, via `shotgun`, a built-in files previewer

**2**. Externally, via the `BFG` script (as a plugin)

### Shotgun

<p align="center"><img src="https://i.postimg.cc/mks6Ygs2/file-previewer.png"></p>
<h4 align="center">Fzf tab completion with file previews using the shotgun</h4>

#### a. Usage

Executed via the `--preview` command-line switch, `shotgun` generates a preview of any file passed as argument. For example:

```sh
clifm --preview myfile.txt
```

Though it may be used as a standalone and general purpose file previewer (similar in this regard to [pistol](https://github.com/doronbehar/pistol)), it is mainly aimed to be used by **clifm**'s tab completion running in [FZF mode](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions): every time tab completion is invoked for files, `shotgun` will be executed with the currently highlighted file as argument (as described above), generating a preview of the corresponding file using the application defined in the [configuration file](#b-configuration-file).

`Shotgun` is also used by the [`view` command](https://github.com/leo-arch/clifm/wiki/Introduction#view) to preview files in the current directory in full screen.

To enable **image previews**, consult the [image previews](https://github.com/leo-arch/clifm/wiki/Advanced#d-getting-image-previews-with-the-shotgun) section below.

Set the `FzfPreview` option in the [main configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file) to `false` (or run with `--no-fzfpreview`) to disable this feature.

Finally, and since previewing large files can be problematic, specially in terms of performance, it is possible to set a size-limit to the previewer using the `PreviewMaxSize` option in the [main configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc). For example, `PreviewMaxSize=100M` will prevent files bigger than 100Mb from being previewed.

#### b. Configuration file

Previewing applications (based on either MIME type or filename) are defined in a [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/preview.clifm) (`$XDG_CONFIG_HOME/clifm/profiles/PROFILE/preview.clifm`) using the same syntax used by [`Lira` (the builtin file opener)](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener). Run `view edit` (or press <kbd>F7</kbd>) to edit the configuration file.

You can set an alternative configuration file via the `--shotgun-file` command-line option.

#### c. Customization

To customize the appearance of the preview window, use the `--preview-window` option (plus `--color` if you want to set the border color as well) in the `FzfTabOptions` line in the current [color scheme file](https://github.com/leo-arch/clifm/wiki/Customization#theming) (`cs edit` or <kbd>F8</kbd>). For example, if you want bold red top and bottom borders for the preview window:

```
--preview-window=border-horizontal --color='border:1:bold'
```

#### c.1. Keybindings for the preview window

| Key | Action |
| --- | --- |
| <kbd>Alt+p</kbd> | Toggle the preview window on/off |
| <kbd>Ctrl+Up</kbd> / <kbd>Shift+Up</kbd> | Scroll the preview window up one line |
| <kbd>Ctrl+Down</kbd> / <kbd>Shift+Down</kbd> | Scroll the preview window down one line |
| <kbd>Alt+Up</kbd> | Scroll the preview window up one page |
| <kbd>Alt+Down</kbd> | Scroll the preview window down one page |

Keybindings can be customized using the `--bind` option in the `FzfTabOptions` field in the color scheme file.

Consult [fzf(1)](https://www.mankier.com/1/fzf) for more information.

#### d. Getting image previews with the shotgun

<h4 align="center">Previewing images via the <i>clifmimg</i> plugin</h4>
<p align="center"><img src="https://i.postimg.cc/vH9qnGJY/unicode.png"></p>

By default, image previews are disabled. To enable them, run `view edit` (or press <kbd>F7</kbd>) to edit shotgun's configuration file and **uncomment** the `clifmimg` lines at the top of the file. For example:

```sh
^image/.*=~/.config/clifm/clifmimg image %f %u;
```

For specific details consult the [image previews](https://github.com/leo-arch/clifm/tree/master/misc/tools/imgprev#image-previews-via-ueberzug) dedicated page.

### BFG - **Clifm**'s files previewer

<h4 align="center">The <i>fzfnav</i> plugin doing its previewing stuff</h4>
<p align="center"><img src="https://i.postimg.cc/PfWnw9Xd/file-preview.png"></p>

_If we have a ranger, and a rifle, and a pistol (and now a shotgun as well), why not a [BFG](https://en.wikipedia.org/wiki/BFG_(weapon))?_

The `fzfnav` plugin uses [FZF](https://github.com/junegunn/fzf) to navigate the filesystem and [BFG](https://github.com/leo-arch/clifm/blob/master/plugins/BFG.sh) (a script similar to Ranger's `scope.sh` located in the plugins directory) to show file previews. Bear in mind that, though as capable as `shotgun`, `BFG` is a shell script completely external to _clifm_, and thereby much slower than the shotgun.

A [configuration file](https://github.com/leo-arch/clifm/blob/master/plugins/BFG.cfg), located in the plugins directory itself, is available to customize `BFG`. This is the list of general options:

| Option | Default value | Description |
| --- | --- | --- |
| `BFG_FILE` | `${XDG_CONFIG_HOME:-$HOME/.config}/clifm/plugins/BFG.sh` | Location of the `BFG` script |
| `OPENER` | `clifm` | File opener used to open files |
| `PREVIEWDIR` | `${XDG_CACHE_HOME:-$HOME/.cache}/clifm/previews` | `BFG` caches images to speed up the previewing process. Specify here where to store these cached files |
| `USE_SCOPE` | `0` | Set to `1` to use Ranger's scope previewer |
| `SCOPE_FILE` | `${XDG_CONFIG_HOME:-$HOME/.config}/ranger/scope.sh` | Location of the `scope.sh` script |
| `USE_PISTOL` | `0` | Set to `1` to use pistol |
| `PREVIEW_IMAGES` | `0` | Set to `1` to enable image previews |
| `PLAY_MUSIC` | `0` | Set to `1` to automatically play sound files |
| `ANIMATE_GIFS` | `0` | Set to `1` to animate GIF's instead of displaying an static image |
| `FALLBACK_INFO` | `1` | `BFG` will try to print file information if no previewing application is found. Set to `0` to disable this behavior |

The `BFG` configuration file also allows you to specify applications to preview different kinds of files. It is highly recommended to set these values to prevent `BFG` from scanning the system looking for available applications. Setting these values will thus speed up the previewing process. Of course, you can also edit both `fzfnav` and `BFG` scripts to your liking, for example, adding custom previewing applications. If you decide to do this, bear in mind the logical structure of the previewing process:

**1)** The `fzfnav` script will first read the configuration file (`BFG.cfg`) looking for user defined values.\
**2)** If no value was set for a given option, `fzfnav` will scan the system looking for an appropriate application.\
**3)** Once the application was found (either via `1` or `2`), an environment variable will be used to store the corresponding value.\
**4)** `BFG.sh` will be executed: it will launch the previewing application as specified by the corresponding environment variable.  

#### Files previewing dependencies

This is a list of applications needed to preview different file types.

| File type | Dependencies<sup>1</sup> |
| --- | --- |
| archives | atool, bsdtar or tar |
| audio | ffmpeg, mplayer or [mpv](https://github.com/mpv-player/mpv) |
| directories | ls, tree, [exa](https://github.com/ogham/exa), or [lsd](https://github.com/Peltoche/lsd) |
| DjVu | djvulibre or djvutxt |
| docs | libreoffice, [catdoc](https://github.com/petewarden/catdoc), [odt2txt](https://github.com/dstosberg/odt2txt), [pandoc](https://github.com/jgm/pandoc) |
| epub | epub-thumbnailer |
| files info | [exiftool](https://github.com/exiftool/exiftool), [mediainfo](https://github.com/MediaArea/MediaInfo) or file |
| fonts | [fontpreview](https://github.com/sdushantha/fontpreview) or [fontforge](https://github.com/fontforge/fontforge) |
| highlight | [bat](https://github.com/sharkdp/bat), highlight or pygmentize |
| images | imagemagick, and either the Kitty terminal, [ueberzug](https://github.com/ueber-devel/ueberzug), or, to display images a text, [viu](https://github.com/atanunq/viu), [catimg](https://github.com/posva/catimg), [img2txt](https://github.com/hit9/img2txt), or [pixterm](https://github.com/eliukblau/pixterm) |
| json | python or pq |
| markdown | [glow](https://github.com/charmbracelet/glow) |
| PDF | pdftoppm, [pdftotext](https://github.com/jalan/pdftotext) or mutool |
| Postscript | ghostscript |
| torrent | transmission-cli |
| videos | [ffmpegthumbnailer](https://github.com/dirkvdb/ffmpegthumbnailer) |
| web | w3m, linx, elinks or [pandoc](https://github.com/jgm/pandoc) |

Unlike Ranger's scope, `BFG` does not need to check for available previewing applications for each highlighted/selected file, since previewing applications are checked only once when `fzfnav` is invoked; then, the list of applications is passed to `BFG`, so that it already knows what to use for each file type case.

It is highly recommended nonetheless to edit `BFG` configuration file and set your preferred/installed previewing applications, preventing thus `fzfnav` from performing these checks itself, and thereby, improving performance.

For those file types that need to be converted into images before being displayed (GIF's, PDF's, Videos, Postscript files, office documents, and so on), the corresponding images are cached (in `${XDG_CACHE_HOME:-$HOME/.cache}/clifm/previews`) to avoid the process of converting files once and again. If possible, preview images will be loaded from the cache directory for better performance.

Cached images are stored using `MD5` hashes instead of the original filenames to uniquely identify files.

### Replacing BFG

However, `fzfnav` supports the use of both Ranger's `scope.sh` script and `pistol` instead of `BFG` definitions for files previews. To use `scope`, edit the `BFG.sh` script and set **USE_SCOPE** to 1 and **SCOPE_FILE** to the correct path to the scope.sh file (normally `$HOME/.config/ranger/scope.sh`). To use `pistol` instead, set **USE_PISTOL** to 1.

Of course, you can always replace the `BFG` by the [shotgun](#shotgun).

---

## Git integration

The `git_status.sh` plugin is not intended to be used as a normal plugin, that is, executed via an action name, but rather to be executed as a [prompt command](https://github.com/leo-arch/clifm/wiki/Customization#profile-and-prompt-commands). Add the following line to the main configuration file (run `config` and look for the PROMPT COMMANDS section):

```bash
promptcmd /usr/share/clifm/plugins/git_status.sh
```

After doing this you should see the current git status immediately before each new prompt:

![git](https://i.postimg.cc/QCbzyLC5/git-integration.png)

Whereas this plugin provides basic Git integration, it could be easily modified (it is just a few lines long) to include whatever git function you might need.

---

## Icons :smirk:
<h4 align="center">Clifm with <i>icons-in-terminal</i></h4>
<p align="center"><img src="https://i.postimg.cc/66YnNsKY/clifm-icons.png"></p>

To use icons temporarily, run **clifm** with the `--icons` option, or, while in **clifm**, enter `icons on`.

To enable icons permanently, edit the [main configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc) and set the `Icons` option to `true`.

By default, [Nerdfonts](https://www.nerdfonts.com) is used as icon set.

> [!NOTE]
> Before version 1.26.6, you need to [recompile](https://github.com/leo-arch/clifm/blob/master/src/README.md#4-compilation) **clifm** as follows:
>
>```sh
>export CPPFLAGS="$CPPFLAGS -D_NERD"
>make
>```

To use a different icon set, it is necessary to recompile:

a) **emoji-icons**:
* Install an emoji font.
* [Recompile](https://github.com/leo-arch/clifm/blob/master/src/README.md#4-compilation) **clifm** as follows:

```sh
export CPPFLAGS="$CPPFLAGS -DEMOJI_ICONS"
make
```
> [!NOTE]
> Before version 1.26.6, `emoji-icons` was the default icon set, so there is no need for recompilation.

b) **icons-in-terminal**: 
* Install [icons-in-terminal](https://github.com/sebastiencs/icons-in-terminal) following the [official instructions](https://github.com/sebastiencs/icons-in-terminal#installation).
* [Recompile](https://github.com/leo-arch/clifm/blob/master/src/README.md#4-compilation) **clifm** as follows:

```sh
export CPPFLAGS="$CPPFLAGS -D_ICONS_IN_TERMINAL"
make
```

### Customizing icons

For the time being there is no option to customize icons. However, if you feel adventurous, you can edit the source code and [recompile the program](https://github.com/leo-arch/clifm/blob/master/src/README.md#4-compilation). Icons are defined in the [icons.h](https://github.com/leo-arch/clifm/blob/master/src/icons.h) header file in the form of constants taken from [icons-in-terminal.h](https://github.com/leo-arch/clifm/blob/master/src/icons-in-terminal.h) (provided by the [icons-in-terminal](https://github.com/sebastiencs/icons-in-terminal) project), [icons-nerdfont.h](https://github.com/leo-arch/clifm/blob/master/src/icons-nerdfont.h), and [icons-emoji.h](https://github.com/leo-arch/clifm/blob/master/src/icons-emoji.h).

Changing icons is done by replacing the appropriate value for each icon you want to change. For example, the `icons.h` file specifies that (when using `icons-in-terminal` icons) the icon for files ending with `.pdf` is `ICON_PDF`, whose value is set to `FA_FILE_PDF_O`, defined as `\ue27a` in `icons-in-terminal.h`. So, to change the icon for filenames ending with `.pdf`, you only need to edit the value of `ICON_PDF` in `icons.h`. You can choose one of the following procedures:

1) Change the value of `ICON_PDF` to the Unicode code point you want, say `\u1234`:
```c
ICON_PDF = "\u1234";
```

or, 

2) Directly assign this value to the corresponding file extension:
```c
{"pdf", "\u1234", RED},
```

As you can see, the icons color could be easily customized in this same file, using macros (here `RED`) for ANSI escape codes, or these escape codes themselves. So, to make PDF icons bold blue, replace `RED` by the appropriate color code:
```c
{"pdf", "\u1234", "\x1b[1;34m"},
```

**Note**: `emoji-icons` use their own color, so that there is no need to manually specify any color. \
**Note 2**: The icons check precedence is performed from greater to lesser specificity:
1. Filename or filename.extension (try to match exact filenames)
2. Extension
3. File type

Bear in mind that, if running in [light mode](https://github.com/leo-arch/clifm/wiki/Specifics#light-mode), only the file type check (3) is performed.

### Issues with icons

**a)** Too little space between icons and filenames. Some VTE-based terminals, for example, render icons (specifically Nerdfonts) in a way that icons and filenames are too close to each other.  In this case, you can increase this space setting the `IconsGap` option in the configuration file to `2`. Valid values for this option are: `0`, `1` (default), and `2`. Of course, if you feel there's too much space between icons and filenames, you can try setting `IconsGap` to `0`.

**b)** If experiencing some other issue when trying to enable icons, consider the following suggestions:

**1)** Make sure a proper font is installed. Consult the [icons section](#icons-smirk). \
**2)** Check whether your terminal supports Unicode:
* Issue this command on it: `echo -e '\xe2\x82\xac'`. It should print an euro sign. If not, it most likely does not support Unicode.

**3)** If using a patched `Nerdfont`, your terminal must be set to use this font, either via the GUI, if available, or the `.Xresources` file. If the latter:
* List font names: `fc-list | cut -d: -f2 | sort -u`
* Now, edit `~/.Xresources` and use the chosen font (name) for your terminal (say, `urxvt`):
```sh
URxvt*font: xft:NAME:size=12
```

---

## Files filters

**Clifm** provides multiple ways to filter files in the current directory.

### 1. Dot filter

Used to permanently exclude/include hidden files (more specifically dotfiles) from the file list.

Use `-a`, `--show-hidden` to enable hidden files, and `-A`, `--no-hidden` to disable them.

Use the `hh` command (or <kbd>Alt+.</kbd>) to toggle hidden files on/off on the fly.

#### 1.b `.hidden` files

The usual way to hide files in Unix environments is via the use of dotfiles. But renaming files (just to make them hidden) is not always possible or desirable: renaming `~/Downloads` to `~/.Downloads` without affecting the rest of the system is just not possible.

Files listed in a special file named `.hidden` in the current directory will be hidden as well (even if they do not start with a dot) _whenever hidden files are not shown_.

Lines in a `.hidden` file are of two types: plain filenames and wildcards. Note that, when specifying plain filenames, only base names (that is, names of files in the current directory) are allowed: lines containing a slash character are ignored.

For example, to hide all `.pdf` files, plus the directory `Secret` and all files starting with `test` in the `~/Downloads` directory, create a file named `.hidden` in `~/Downloads` and add the following lines:

```
/These files will be hidden:
Secret
test*

/And these too
*.pdf
```

**Note**: Empty lines are ignored, and lines starting with a slash (`/`) are comments (and thereby ignored as well).

**This feature is disabled by default**. To enable it, set `ReadDotHidden` to `true` in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc).

### 2. Directories filter

Use the <kbd>Alt+,</kbd> keybinding to toggle `list-directories-only` on/off. The `--only-dirs` command-line flag can be used as well. 

### 3. Files filter (either by name or file type)

Used to filter files by name (via a regular expression) or by file type (via a file type character). Use the exclamation mark (`!`) at the beginning of a query to invert the meaning of the query.

Supposing you want to exclude backup files (ending with `~`), the three possible procedures would be:

a. Via the **CLIFM_FILTER** environment variable:

```sh
export CLIFM_FILTER='!.*~$'
# or
CLIFM_FILTER='!.*~$' clifm
```

**Note**: If using double quotes, escape the exclamation mark to prevent the shell from expanding the expression: `CLIFM_FILTER="\!.*~$"`

b. Via the **Filter** option in the configuration file:

```sh
Filter=!.*~$
```

c. Via the [`ft` command](https://github.com/leo-arch/clifm/wiki/Introduction#ft-filter) (do not quote the expression):

```sh
ft !.*~$
```

**Note**: Only the second procedure provides a permanent files filter.

To filter by file type, instead of filename, use the `=` keyword (see below). For example, to list only symbolic links in the current directory

```sh
ft =l
```

or, to exclude socket files:

```sh
ft !=s
```

Once you are done, unset the filter:

```sh
ft unset
```

See below for the list of [available file type characters](#available-file-type-characters).

### 4. The quick search function

Use the quick search function (supporting both regular expressions, wildcards, and invert matching) to temporarily filter the current list of files. See the [search section](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching) for more information.

**Note**: There is a fourth files filter that searches for files not by names, but by content. The [rgfind.sh](https://github.com/leo-arch/clifm/blob/master/plugins/rgfind.sh) plugin, bound by default to the `//` action, uses [ripgrep](https://github.com/BurntSushi/ripgrep) and [fzf](https://github.com/junegunn/fzf) to interactively search for files by inspecting their content. For example, to get the list of C files in the current directory calling **strncmp**(3):

```
// strncmp
```

### 5. Filter expressions

When working with large lists of files, it is often useful to be able to quickly filter files, either by filename, MIME type, or file type.

**1.** To filter files by **filename**, use the appropriate glob expression and then hit <kbd>TAB</kbd>:<sup>1</sup>

```sh
p *.PDF<TAB>
```

or as a quick search:

```sh
/*.PDF<TAB>
```

**2.** Filter files by **MIME type** using the `@` keyword. For example:

```sh
@<TAB>
```
to list all MIME types found in the current directory.

You can also use a query string (which could be any of the MIME types found before or a custom string). For instance:

```sh
@image<TAB>
```

will print all files in the current directory whose MIME type includes the given query string, in this case, `image`.

To directly operate on all files matching the given query, use the `@QUERY` construct. For example, to get file properties for all image files:

```sh
p @image
```

**3.** Filter files by **file type** using the `=` keyword

```sh
=<TAB>
```
This lists all file types available in the current directory.

Use a file type character<sup>1</sup> to get the list of files matching that specific file type. For example:

```sh
=d<TAB>
```

to get the list of all _directories_ in the current directory.<sup>2</sup>

Or, if you need rather the list of executable files:

```sh
=x<TAB>
```

To directly operate on _all_ files of a given file type, use the `=FILE-TYPE-CHAR` construct. For example, to get file properties for all executable files and symlinks in the current directory:

```sh
p =x =l
```

The `=x` and `=l` expressions will be automatically expanded to executable files and symlinks respectively after pressing <kbd>Enter</kbd>. 

<sup>1</sup> _Multi-selection is available if using the [fzf tab completion mode](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion)_. \
<sup>2</sup> <kbd>Alt+,</kbd> can also be used to toggle `list-directories-only` on/off.

#### Available file type characters

| Char | Description |
| --- | --- |
| `b` | Block devices |
| `c` | Character devices |
| `C` | Files with capabilities<sup>1</sup> <sup>2</sup> |
| `d` | Directories |
| `D` | Empty directories<sup>2</sup> |
| `f` | Regular files |
| `F` | Empty regular files<sup>2</sup> |
| `g` | SGID files<sup>2</sup> |
| `h` | Multi-hardlink files (directories excluded)<sup>2</sup> |
| `l` | Symbolic links |
| `L` | Broken symbolic links<sup>2</sup> |
| `O` | Doors (Solaris only) |
| `o` | Other-writable files<sup>2</sup> |
| `p` | FIFO/pipes |
| `P` | Ports (Solaris only) |
| `s` | Sockets |
| `t` | File with the sticky bit set<sup>2</sup> |
| `u` | SUID files<sup>2</sup> |
| `x` | Executable files<sup>2</sup> |

<sup>1</sup> Only for tab completion \
<sup>2</sup> Not available in light mode

#### Grouping files (via automatic expansion)

Using the above mentioned features, **clifm** allows you to easily group and operate on groups of files. For example:

```sh
vt :b @image =l =x *.txt t:work sel
```
opens a [virtual directory](#virtual-directories) (via the `vt` plugin) automatically expanding the above expressions as follows:

| Expression | Description |
| --- | --- |
| `:b` | All you bookmarks |
| `@image` | All image files (filtered by MIME type) in the CWD<sup>1</sup> |
| `=x` | All executable files (CWD) |
| `=l` | All symbolic links (CWD) |
| `*.txt` | All .txt files (CWD) |
| `t:work` | All files tagged as `work` |
| `sel` | All selected files |

<sup>1</sup> Technically, all files whose MIME type contains the string `image` 

If you need rather to operate only on _some_ files of a given group, hit <kbd>TAB</kbd> immediately after the corresponding expression:

```sh
p sel<TAB>
```

to list and choose from selected files.

Or

```sh
p =d<TAB>
```

to list and choose from all directories in the current directory.

Or

```sh
p *.pdf<TAB>
```

to list and choose from all PDF files in the current directory.

Note that these automatic expansions can be used as well with any shell command, say **ls**(1):

```sh
ls =x @pdf
```

---

## Virtual directories

**Clifm** is able to read and list files from the standard input stream (**STDIN**). Each file in the list should be an absolute path, terminated with a new line character (`\n`) and stripped from extra characters not belonging to the path itself. The size of the input stream buffer is 262MiB (65536 paths, provided each path takes **PATH_MAX** bytes (4096 by default)).

Each file passed via standard input is stored as a symbolic link pointing to the original file in a temporary directory (called here virtual directory) with read-only (0500) permissions. By default, the system temporary directory (usually `/tmp/clifm/USER/vdir.XXXXXX`, where XXXXXX is a random six digits string) is used. To specify a custom virtual directory use the `--virtual-dir` command-line flag. This directory, and all its contents, will be deleted at program exit.

The user can operate on these files as if they were any other regular file, since **all operations performed on these symbolic links** (provided the current working directory is the virtual directory where all these files are stored) **are performed on the target files and NOT on the symbolic links themselves**.

Once in the virtual directory, files are listed by default using only the base name of the target file. For example, if the target file is `/home/user/Downloads/myfile.tar.gz`, this file will be listed as `myfile.tar.gz`. If this file already exists in the virtual directory (because there is another target file with the same base name, say, `/home/user/Documents/tars/myfile.tar.gz`), a random six digits suffix will be appended to the file (for instance, `myfile.tar.gz.12Rgj6`).

Since this listing mode does not allow the user to get a clear idea of the actual location of each listed file, a keybinding (by default <kbd>Alt+w</kbd>) is available to toggle short (base names only) and long filenames: in this latter case, filenames are listed using the full path to the target file, replacing slashes by colons (`:`). For example, if the target file is `/home/user/Downloads/myfile.tar.gz`, it will be listed in the virtual directory as `home:user:Downloads:myfile.tar.gz`.
 
If you prefer the long names approach, you can use the `--virtual-dir-full-paths` command-line flag. 

**Tip**: If filenames are too long, specially if using the long name mode, you can toggle max name length on/off pressing <kbd>Ctrl+Alt+l</kbd>.

**Note**: Since the virtual directory is deleted at program exit, the restore last path function is disabled when listing in this way.

**Clifm** provides to ways of using virtual directories:

1. Reading files from the standard input
2. Listing sets of files via the [virtualize.sh](https://github.com/leo-arch/clifm/blob/master/plugins/virtualize.sh) plugin (which is in fact a special use case of point 1)

### 1. Standard input

Examples:

```sh
ls -Ad /var/* | clifm
```

This command will pass all files in `/var` to **clifm**

If you need to perform more specific queries, you can use **find**(1) as follows:

```sh
find -maxdepth 1 -size +500k -print0 | tr '\0' '\n' | sed 's/\.\///g' | clifm --no-restore-last-path
```

The above command will pass all files in the current directory bigger than 500KiB to **clifm**.

**Note**: If restore-last-path is enabled in the configuration file, and you pass to **clifm** relative paths, and **clifm**'s last path is not the current directory, then it has no way to locate those files in the filesystem. To avoid this scenario, always run with `--no-restore-last-path`.

You can also use stream redirection:

```sh
ls -Ad $PWD/* > list.txt
clifm < list.txt
```

### 2. The virtualization plugin

The [virtualize.sh](https://github.com/leo-arch/clifm/blob/master/plugins/virtualize.sh) plugin, bound by default to the `vt` action name, is intended to provide an easy way of listing sets or collections of files, such as selected, tagged, or bookmarked files. For example, to send all selected files to a virtual directory, you can issue this command:

```sh
vt sel
```

and, if you want rather files tagged as `PDF`:

```sh
vt t:PDF
```

Of course, individual files can also be used:

```sh
vt file1 file2 file3
```

Once executed, the `vt` plugin will launch a new instance of **clifm** (on a new terminal emulator window)<sup>1</sup> where you can operate on the specified files as if they were just normal files. Once done, quit this new instance (via the `q` command) to return to the primary instance of **clifm**.

<sup>1</sup> By default, the terminal emulator used is `xterm`, but can easily be customized by editing the plugin script (`virtualize.sh`).

If navigating the filesystem, you can quickly go back to the virtual directory using the `-d` option:

```sh
vt -d
```

The navigation keys (see the [Navigation section](https://github.com/leo-arch/clifm/wiki/Common-Operations#navigation)) and the **CLIFM_VIRTUAL_DIR** environment variable are also available: <kbd>Shift+Left</kbd>/<kbd>Shift+Right</kbd> or `cd $CLIFM_VIRTUAL_DIR`.

**Tip**: [Write an alias](https://github.com/leo-arch/clifm/wiki/Customization#aliases) to make this even easier:

```sh
alias vtd='cd $CLIFM_VIRTUAL_DIR'
```

---

## Wildcards and REGEX

Wildcards and regular expressions are understood by all **clifm** internal commands, though they are mostly useful for searching and selecting files.

> [!NOTE]
> Since 1.28.18, the `gl:` and `re:` prefixes are used to specify whether to interpret the current expression as regex or as glob. For example, `p gl:*.doc`, or `p re:.*\.doc$`. If no prefix is used, **clifm** will expand the expression using the style specified by the `MatchingStyle` option in the configuration file (which defaults to `glob`). In this case, `p *.doc` and `p gl:*.doc` are expanded in the same way.

You can certainly do something like this:

```sh
cd Do*
```

to access a directory called `Documents`.

**NOTE**: If more than one file matches your glob expression, the first one will be used. A better (more secure) alternative in this case would be to use [tab completion](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-and-completions)

However, the true power of glob and regular expressions is manifested by the [search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching) and [selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) functions. For example:

```sh
/*.png
```

or (using now a regular expression)

```sh
/re:.*\.png$
```
to list all files in the current directory ending with `.png`. Another example:

```sh
s re:.*\.[ch]$
```
to select all C source (`.c`) and header (`.h`) files in the current directory.

For more information consult the [search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching) and [selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) sections.

---

## Multiple instances

Sometimes it is useful to have several open windows each running a terminal, and, in our case, **clifm**. Indeed, you can browse files in one instance of the program, pick or select a few files, and then operate on these files using a second (or third) instance, for example, to copy or move selected files to a new directory, or whatever you like. 

Using multiple terminal windows is not the only way though: you can also use some terminal multiplexer like Tmux, GNU Screen or [dvtm](https://github.com/martanne/dvtm).

A better, because native, alternative to this procedure is the use of **clifm**'s [workspaces](https://github.com/leo-arch/clifm/wiki/Specifics#workspaces): do not change windows, no even terminals; just switch workspaces with a single keybinding (`Alt+[1-4]`)!

---

## CD on quit

This shell function allows your shell to cd to the last directory visited by **clifm** to keep directories in sync. The general procedure is as follows: run **clifm** and, after exit, read the `.last` file and cd to the path specified there.

1) Customize the function below (you can find it in `/usr/share/clifm/functions/cd_on_quit.sh`) as you need:

```sh
c() {
	clifm "--cd-on-quit" "$@"
	dir="$(grep "^\*" "${XDG_CONFIG_HOME:=${HOME}/.config}/clifm/.last" 2>/dev/null | cut -d':' -f2)";
	if [ -d "$dir" ]; then
		cd -- "$dir" || return 1
	fi
}
```

2) Add this line to your shell configuration file (e.g., `.bashrc`, `.zshrc`, etc):

```sh
source /usr/share/clifm/functions/cd_on_quit.sh
```

Note: If you're using the Fish shell, use `cd_on_quit.fish` instead.

3) Restart your shell for changes to take effect.
4) Run **clifm** using the name of the function above instead of the usual `clifm`:

```sh
c [OPTIONS] [PATH]
```

Once you quit **clifm**, your shell will automatically change to the last visited directory.

---

## File picker

The [file picker plugin](https://github.com/leo-arch/clifm/blob/master/plugins/file_picker.sh) allows you to use **clifm** as a file selector/picker for another shell command or program.

Usage:

```sh
file_picker.sh [FILE]
```

**Clifm** will be executed as usual. Select the files you need and exit. If FILE is specified, selected files are written to FILE, or to stdout otherwise.

Usage example:

```sh
ls -ld $(file_picker.sh)
```

Note that by default `xterm` is used as terminal emulator. Edit the plugin file and set the CLIFM_TERM variable to your preferred terminal application (you can also set **CLIFM_TERM** as an environment variable). For example:

```sh
export CLIFM_TERM="alacritty"
ls -ld $(file_picker.sh)
```

---

## File lister (ls-mode)

**Clifm** can be used as a simple file lister via the `--list-and-quit` command-line option. For example:

```bash
# Use an ls-like style
clifm --list-and-quit --no-clear-screen --no-eln --no-classify /bin
```

To simplify this long command, write an alias in the corresponding shell configuration file (say `~/.bashrc`):

```bash
alias lsc='clifm --list-and-quit --no-clear-screen -no-eln --no-classify'
```
Now run your alias as any other command (adding extra options as required):

```sh
lsc --icons /bin
```

or, to view file metadata (long view) and hidden files:

```sh
lsc -al /bin
```

To customize the information displayed in long view, use the `--prop-fields` switch. For example, to display exactly the same fields displayed by **ls**(1) by default (permissions, links, user/group ID names, size in bytes, and modification time):

```sh
lsc -al --prop-fields="plISm" /bin
```

Consult the [File details](https://github.com/leo-arch/clifm/wiki/Common-Operations#longdetail-view-mode) section for more information.

> [!TIP]
> Since version 1.28.15, the option `--ls` works the same as `--list-and-quit`, but in a more ls-like style. It implies: `--no-clear-screen`, `--no-eln`, `--no-classify`, `--show-hidden=false`, `--group-dirs=false`, `--sort=name`, `--no-dereference`, and `--names-last`.

> [!IMPORTANT]
> Unlike **ls**(1), **clifm** does not list files passed via the command line, but only files in the **directory** specified as the first non-option parameter.
> Also, bear in mind that **clifm**'s command-line switches are not the same as those used by **ls**(1) nor any other file lister. Run `clifm --help` for more information.

---

## stat(1) replacement

Via the `--stat` command-line switch, **clifm** works like the old **stat**(1) command: print information about the specified file and exit. Example:

```sh
clifm --stat ~/Downloads
```

or, if you prefer the full stat mode (symlinks are always dereferenced and directory sizes are computed recursively):

```sh
clifm --stat-full ~/Downloads
```
> [!TIP]
> `--stat-full` is equivalent to `--stat --dereference --total-size`.

> [!NOTE]
> While `--stat` runs internally the [`p` command](https://github.com/leo-arch/clifm/wiki/Introduction#p-prop), `--stat-full` runs rather the [`pp` command](https://github.com/leo-arch/clifm/wiki/Introduction#p-prop).

You may want to create a shell alias for these commands. For instance

```sh
alias p="clifm --stat"
alias pp="clifm --stat-full"
```

Afterwards you can use any of these aliases instead of `stat`:

```sh
p ~/Downloads
```
or
```sh
pp ~/Downloads
```

---

## Subshell notification

Since **clifm** can spawn a subshell from within itself (via the `;` or `:` command prefix), it is useful to add a prompt notice to let the user know that this shell has been spawned from **clifm**.

To achieve this, source this file: `/usr/share/clifm/functions/subshell_notice.sh` from your shell configuration file (say `~/.bashrc`, `~/.zshrc`, etc), and then restart your shell:

```sh
source /usr/share/clifm/functions/subshell_notice.sh
```

You can also copy the following line to your shell configuration file (after the `PS1` assignment line):

```sh
[ -n "$CLIFM" ] && PS1="$PS1"'(clifm) '
```

---

## Bulk operations

### 1. Rename files in bulk

Let's suppose you have a bunch of files named like this:

```
abc1
abc2
abc3
...
```

It is clear that renaming the files one by one with the shell `mv` command is not a great solution. This is where a bulk rename function comes in handy. To invoke this function in **clifm** use the [`br` command](https://github.com/leo-arch/clifm/wiki/Introduction#br-bulk) followed by the names of those files to be renamed. Wildcards and regular expressions are allowed. For example:

```
br abc*
```

Each filename to be renamed will copied to a text file and opened via the [default associated application](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener) for text files. Here you can modify each filename as you please. Once the file is saved and the editor is closed, **clifm** will ask for confirmation: if you accept, all files will be renamed at once.

### 2. Remove files in bulk

See the [`rr` command](https://github.com/leo-arch/clifm/wiki/Introduction#rr)

**Note**: Note that both things, bulk remove/rename, can be achieved at once using the [**vidir**(1)](https://linux.die.net/man/1/vidir) shell command. If **vidir**(1) is preferred over `br` and `rr`, you can make use of an [alias](https://github.com/leo-arch/clifm/wiki/Customization#aliases):

```sh
br="vidir"
```

### 3. Create files in bulk

See the [`bn` plugin](https://github.com/leo-arch/clifm/wiki/Advanced#plugins).

### 4. Create symbolic links in bulk

See the [bl command](https://github.com/leo-arch/clifm/wiki/Introduction#bl).

---

## Archives

By invoking some external tools, **clifm** provides archiving and compression support. This is the list of dependencies:

| Dependencies | Functions |
| --- | --- |
| `zstd` | Everything related to Zstandard |
| `mkisofs` (provided by cdrtools) | Create an ISO 9660 file |
| `7z` (provided by `p7zip`) | Operate on ISO 9660 files | 
| [archivemount](https://github.com/cybernoid/archivemount) | Mount archives |
| `atool` | Extraction/decompression, listing, and repacking archives |

The commands used to manage archives are `ac` and `ad`, the former for compression/archiving and the latter for decompression/dearchiving.

### 1. Archiving

Archiving files, via the `ac` command, involves only two steps:

1) Select files to be archived. This can be done either via the [selection function](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) (`s`) or directly telling `ac` what files are to be archived:

```
s FILES(s)
```
and then
```
ac sel
```

or

```
ac FILE(s)
```

2) The user will be asked for the archiving/compression type, which must be indicated via the file extension. For example: `filename.xz`. If no extension is provided `.tar.gz` is used instead.

### 2. Dearchiving

For dearchiving/decompressing files use the `ad` command as follows:

```
ad FILE(s)
```

The user will be presented with the following menu:

```
[e]xtract [E]xtract-to-dir [l]ist [m]ount [r]epack [q]uit
```

Select the desired operation.

> [!NOTE]
> Mounted archives are automatically unmounted at program exit (since 1.28.8). \
> To manually unmount an archive, use **umount**(8) over the mountpoint. \
> Mountpoints are created under `$TMPDIR/clifm-$USER/mnt/` (before 1.28.8: `~/.config/clifm/profiles/PROFILE/mounts`). \
> To quickly change to the mountpoints directory, enter `mnt:` (since 1.28.8).

> [!NOTE]
> Note that, in the case of **ZIP-based** files, such as `.odt`, `.docx`, `.apk`, `.epub`, and so on, **clifm** will attempt to dearchive them using either  **unzip**(1) or **7z** (in this order). If none is found, the operation is skipped. Files are extracted into a directoy named like the archive followed by the `-extracted` suffix in the current curectory. For example, the contents of the file named `document.odt`  will be extracted into the directory `document.odt-extracted`. This feature is available since version 1.26.4.

---

## Send files to Android device

There are three steps involved in this procedure (1 and 2 need to be done only once):

### 1. Set up a SSH server on your Android device

**a**. Install [SSH Server](https://play.google.com/store/apps/details?id=com.theolivetree.sshserver&gl=US) from Google Play.

**b**. Run the app, set up your server, and start it. Write down your user name, password, and home directory; you'll need them later to set up the client. You'll also need the device's [IP address](https://www.virtuallocation.com/android-location/find-ip-address-of-android-phone.html).

### 2. Set up the client

**a**. Install `openssh`; it provides `scp`, used by this plugin to remotely copy files.

**b**. In **clifm**, run `cr --edit`<sup>1</sup> to set up the details of our remote location (the Android device). It should be something like this:

```ini
[Android phone]
Options="-P 2222 -o HostKeyAlgorithms=+ssh-dss" # These options will be passed as parameters to scp(1)
Target="android@192.168.0.165:/storage/emulated/0/Download"
```

* `[Android phone]` is the name used to identify this connection. You can set up as many connections as you want, so that a descriptive name is a good idea.
* `2222` is the default port used by `SSH Server`.
* `HostKeyAlgorithms=+ssh-dss` instructs `scp` to use the DSA algorithm to connect to the SSH server (though insecure and deprecated, this is the algorithm used by `SSH Server`).
* `android@192.168.0.165:` is the user name (the one used while setting up the SSH server) and the IP address of the Android device.
* `/storage/emulated/0/Download` is the home directory set in SSH Server. Files will be copied here.

<sup>1</sup> `cr` is an [action name](https://github.com/leo-arch/clifm/wiki/Advanced#plugins) linked to the [cprm.sh](https://github.com/leo-arch/clifm/blob/master/plugins/cprm.sh) plugin.

### 3. Copy files

Run `cr FILE/DIR`, where `FILE/DIR` is the regular file or directory you want to copy.<sup>1</sup> You'll be asked for the remote location by name (using FZF). Finally, you'll be asked for the SSH server password and the file will be copied to `Target` (as specified in step 2).

<sup>1</sup> To copy multiple files at once you can either archive them (see the [ac command](https://github.com/leo-arch/clifm/wiki/Introduction#ac-ad)) and then use this archive as `FILE`, or copy them to an empty directory and then pass this directory as `DIR`.

---

## `cp`/`mv` With a Progress Bar

By default, [`c` and `m` commands](https://github.com/leo-arch/clifm/wiki/Introduction#c-m-md-r) invoke **cp**(1) and **mv**(1) commands. However, none of them includes a progress bar: just wait patiently until they finish their work. There are nonetheless a few alternative implementations able to do precisely this: inform the user about the command progress. **clifm** offers built-in support for three of these implementations, namely, [advcpmv](https://github.com/jarun/advcpmv), [wcp](https://github.com/wheybags/wcp), and **rsync**(1).

Via **clifm**'s configuration file you can choose which implementation to invoke when using the `c` and `m` commands:

* `cpCmd`: Available options are: 0 = regular `cp`, 1 = `advcp`, 2 = `wcp`. Parameters passed to `advcp` are `-giRp SOURCE DEST`. `wcp` takes no option, so that we can only pass `SOURCE DEST`. Parameters passed to `rsync` are `-avP`.

* `mvCmd`: Only two options are available: 0 = regular `mv`, and 1 = `advmv`. Parameters passed to `advmv` are `-gi SOURCE DEST`.

**NOTE**: If you prefer a different implementation, or just a different command/parameters to copy or move files, you can make use of [aliases](https://github.com/leo-arch/clifm/wiki/Customization#aliases). For example, if you want to use `rsync` instead of `cp` to copy big files, set an alias like this:

```bash
alias bcp='rsync -avP'
```
