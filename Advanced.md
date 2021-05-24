# Advanced tricks

## Plugins

Plugins are just scripts or programs (written in any language) able to add, extend or improve CliFM functionalities. Though several plugins
are provided at installation time (in the plugins directory), you can write your owns as you like, with any language you like, and for whatever goal you want. Writing plugins is generally quite easy; but your mileage may vary depending on what you are trying to achieve. A good place to start is examining the provided plugins and reading the actions command description, and the ENVIRONMENT and FILES sections below.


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

**NOTE 2**: The `git_status` plugin is not intended to be used as a normal plugin, that is, executed via an action name, but rather to be executed as a prompt command. Just add the path of the script to the **PROMPT COMMANDS** section in the configuration file:

```
# PROMPT COMMANDS
/usr/share/clifm/plugins/git_status.sh
```

Whereas this plugin provides basic Git integration, it could be easily modified (it is just a few lines long) to include whatever git function you might need.
