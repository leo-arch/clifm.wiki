# Advanced tricks

## Plugins

Plugins are just scripts or programs (written in any language) able to add, extend or improve CliFM functionalities.

| Plugin | Dependencies |
| --- | --- |
| clip | xclip |
| dragondrop | dragon or dragon-drag-and-drop |
| finder | fzf or rofi |
| rgfind | fzf and ripgrep |
| fzfhist | fzf |
| fzfnav | fzf |
| fzfsel | fzf |
| ihelp | fzf or rofi |
| img_viewer | sxiv, feh or lsix |
| jumper | fzf or rofi |
| music_player | mplayer |
| pdf_viewer | pdftotext |
| update | |
| vid_viewer | ffmpegthumbnailer |
| wallpapper_setter | feh, xloadimage or hsetroot |
| git_status | git |

### Dependencies for fzfnav preview function
| Filetype | Dependency |
| --- | --- |
| archives | atool, bsdtar or tar |
| images | imagemagick, and ueberzug or viu or catimg or img2txt |
| fonts | fontpreview or fontforge      |
| docs | libreoffice, catdoc, odt2txt, pandoc |
| PDF | pdftoppm, pdftotext or mutool |
| epub | epub-thumbnailer |
| DjVu | djvulibre or djvutxt |
| Postscript | ghostscript |
| videos | ffmpegthumbnailer |
| audio | ffmpeg, mplayer or mpv |
| web | w3m, linx, elinks or pandoc |
| markdown | glow |
| highlight | bat, highlight or pygmentize |
| torrent | transmission-cli |
| json | python or pq |
| file info | exiftool, mediainfo or file |

**NOTE**: The `fzfnav` plugin uses **fzf**(1) to navigate the filesystem and `BFG` (a script located in the plugins directory) to show previews. However, `fzfnav` supports the use of both Ranger's `scope.sh` script and `pistol` instead of `BFG` definitions for files previews. To use `scope`,just edit the `BFG.sh` script and set **USE_SCOPE** to 1 and **SCOPE_FILE** to the correct path of the scope.sh file (normally `$HOME/.config/ranger/scope.sh`). To use `pistol` instead, set **USE_PISTOL** to 1. You can also edit `fzfnav.sh` to set your preferred previewing applications.

Plugins are found in `/usr/share/clifm/plugins` and `$XDG_CONFIG_HOME/clifm/plugins`, though CliFM will only read from the latter directory.

To list available plugins and associated action names just run the `actions` command.

### Keybindings for plugins

CliFM provides four customizable keybindings for custom plugins. The procedure for setting a keybinding for a plugin is the following:

**1)** Copy your plugin to the plugins directory (or use any of the plugins already in there)

**2)** Link `pluginx` (where `x` is the plugin number [1-4]) to your plugin using the `actions edit` command. For example: 

```
plugin1=myplugin.sh
```

3) Set a keybinding for `pluginx` using the `kb edit` command. For instance: 

```
plugin1:\M-7
```

In this way, <kbd>Alt-7</kbd> will now execute `myplugin.sh`.

### Writing plugins

Though the above plugins are provided at installation time, you can write your owns as you like, with any language you like, and for whatever goal you want. Writing plugins is generally quite easy; but your mileage may vary depending on what you are trying to achieve. A good place to start is examining the provided plugins and reading the `actions` command description, just as the [ENVIRONMENT](https://github.com/leo-arch/clifm/wiki/Specifics#environment) and [FILES](https://github.com/leo-arch/clifm/wiki/Specifics#files) sections.

Here's a general description of the plugins system internals:

**1)** Plugins and CliFM communicate via ENVIRONMENT variables.

**2)** Most of them could be inspected by plugins in order to know some values of the current instance of CliFM:

**CLIFM**: This variable is set to 1 whenever the current process (the plugin) has been spawned by CliFM.

**CLIFM_PROFILE**: Since CliFM works with profiles, it is necessary to know what profile is currently active. This variable contains the currently active profile.

**CLIFM_SELFILE**: The path to the current selection file (containing currently selected files). If the file is not found, there are no selected files.

Once we know these values, almost any other value could be obtained from here: almost everything in CliFM is stored in the corresponding profile directory.

**3)** Finally, plugins communicate with CliFM mainly via a pipe created specifically for this purpose. The path to this pipe can be found in the CLIFM_BUS environment variable.

A plugin can write to this pipe, which, after the plugin's execution, will be read immediately by CliFM. After reading this pipe, if not empty, CliFM could take two possible actions:

a) If the content of the pipe is a directory, it will change to that directory (as if `cd DIR` were executed from within CliFM itself).

b) Else, this content will be taken as a command (just as any command executed in CliFM itsel) and executed as such. For example: "s *".

Plugins can also communicate with CliFM by just editing or modifying CliFM files. For example, to select some files, just add those files to `$CLIFM_SELFILE` (or delete this file to deselect all files).

---

## Git integration

The `git_status.sh` plugin is not intended to be used as a normal plugin, that is, executed via an action name, but rather to be executed as a [prompt command](). Just add the path of the script to the **PROMPT COMMANDS** section in the configuration file as follows:

```
# PROMPT COMMANDS
/usr/share/clifm/plugins/git_status.sh
```

After doing this you should see the current git status immediately before each new prompt:

![git](https://github.com/leo-arch/clifm/blob/master/images/git_integration.png)

Whereas this plugin provides basic Git integration, it could be easily modified (it is just a few lines long) to include whatever git function you might need.

---

## Icons :smirk:

![icons](https://github.com/leo-arch/clifm/blob/master/images/icons.png)

Though CliFM natively supports the use of icons, it is not enabled by default. However, enabling icons is just a two steps away: 

1) Since the icons feature depends on the the [icons-in-terminal](https://github.com/sebastiencs/icons-in-terminal) project, you need to install it first following the [official instructions](https://github.com/sebastiencs/icons-in-terminal#installation).

2) Run CliFM with the `--icons` command line option, or, once in the program itself, just enter `icons on`.

That's it.

---

## File filters

CliFM offers three kinds of file filters:

**a)** A dot filter to permanently exclude hidden files from the files list. There are a few ways of setting the hidden files filter:

Via command line parameters:

Use `-A`, `--show-hidden` to enable hidden files, and `-a`, `--no-hidden` to disable them.

Via commands:

Use `icons on` to enable and `icons off` to disable them.

Via keyboard shortcuts:

Use <kbd>Alt-i</kbd> or <kbd>Alt-.</kbd> to toggle hidden files on/off.

**b)** Files filter via regular expressions to permanently exclude certain groups of filenames, for example, backup files or files ending with a tilde (~). There are three ways of filtering files. Let's suppose you want to exclude files ending with ".ext". In this case, the three possible procedures would be:

1) Via the **CLIFM_FILTER** environment variable:

`export CLIFM_FILTER=".*\.ext$"`

2) Via the **Filter** option in the configuration file (do not quote the expression):

`Filter=.*\.ext$`

3) Via the `ft` command (do not quote the expression):

`ft .*\.ext$`

**NOTE**: Only the second procedure provides a permanent files filter.

**c)** Local filter via the Quick search function (supporting both regular expressions, wildcards, and invert matching) to temporarily filter the current list of files. See the [Search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching) section for more information.
