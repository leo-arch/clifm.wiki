> Simplicity is the ultimate sophistication (Leo Da Vinci)

<p align="center"><img src="https://i.postimg.cc/2SL9NLX2/cow.png"></p>

#### For a very quick introduction take a look at both our [FAQ](https://github.com/leo-arch/clifm/wiki/FAQ) and these [basic usage examples](https://github.com/leo-arch/clifm/wiki/Common-Operations#basic-usage-examples).

---

<p align="right"><br><i>A project that kind of bridges the gap between terminal file managers and pure cli commands.</i></p><p align="right"><a href="https://www.youtube.com/watch?v=CJmcisw9F90">Brodie Robertson</a></p>
<p align="right"><br><i>[…] I think I had been looking for something like this for a long time, and had never put it in words. I used [other file-managers] occasionally, but frequently just found myself doing most of my file administration from the CLI. I think this hits a nice sort of sweet spot right between the two. It feels less like a separate program and more like just putting your shell into "file-management mode".</i></p>
<p align="right"><a href="https://www.reddit.com/r/commandline/comments/nnj5vl/clifm_11_is_here_with_new_features_and_a_decent/gzwfm25/?context=3">Tuerda</a></p>
<!---
<p align="right"><br><i>Halfway between a shell and a TUI file manager […] Nice tool, fluid, intuitive.</i></p>
<p align="right"><a href="https://www.reddit.com/r/commandline/comments/n5j36f/clifm_the_kiss_file_manager_for_the_unix_terminal/gx5nxja/?context=3">Orduval</a></p>
--->

---

## :clipboard: Table of contents

- [Basics](https://github.com/leo-arch/clifm/wiki/Introduction)
  - [What is **clifm**?](https://github.com/leo-arch/clifm/wiki/Introduction#what-is-clifm)
  - [Is it for me?](https://github.com/leo-arch/clifm/wiki/Introduction#should-i-try-clifm)
  - [Main design and goals](https://github.com/leo-arch/clifm/wiki/Introduction#main-design-and-goals)
  - [Dependencies](https://github.com/leo-arch/clifm/wiki/Introduction#runtime-dependencies)
  - [Installation](https://github.com/leo-arch/clifm/wiki/Introduction#installation)
  - [Interface](https://github.com/leo-arch/clifm/wiki/Introduction#interface)
  - [Getting help](https://github.com/leo-arch/clifm/wiki/Introduction#getting-help)
  - [Configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file)
  - [Command-line options](https://github.com/leo-arch/clifm/wiki/Introduction#command-line-options)
  - [Command-line expansions](https://github.com/leo-arch/clifm/wiki/Introduction#command-line-expansions)
  - [Commands](https://github.com/leo-arch/clifm/wiki/Introduction#commands-short-summary)
  - [Keybindings](https://github.com/leo-arch/clifm/wiki/Introduction#keybindings)
  - [Common operations](https://github.com/leo-arch/clifm/wiki/Common-Operations)
    - [ELN (entry list number)](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns)
    - [Navigation](https://github.com/leo-arch/clifm/wiki/Common-Operations#navigation)
    - [Basic file operations](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-operations)
    - [Opening files](https://github.com/leo-arch/clifm/wiki/Common-Operations#opening-files)
    - [Sorting files](https://github.com/leo-arch/clifm/wiki/Introduction#st-sort)
    - [Filtering files](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters)
    - [Selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection)
    - [Search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching)
    - [Bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks)
    - [Trash](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files)
    - [Archives](https://github.com/leo-arch/clifm/wiki/Advanced#archives)
    - [File details](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-details)
  - [FAQ](https://github.com/leo-arch/clifm/wiki/FAQ)

- [**Clifm** specifics](https://github.com/leo-arch/clifm/wiki/Specifics)
  - [Workspaces](https://github.com/leo-arch/clifm/wiki/Specifics#workspaces)
  - [_Kangaroo_, the directory jumper](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-jo-je)
  - [_Lira_, the file opener](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener)
  - [_Shotgun_, the file previewer](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun)
  - [Actions (plugins)](https://github.com/leo-arch/clifm/wiki/Specifics#actions)
  - [Autocommands](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands)
  - [Profiles](https://github.com/leo-arch/clifm/wiki/Specifics#profiles)
  - [Aliases](https://github.com/leo-arch/clifm/wiki/Customization#aliases)
  - [Tab completion (includes _fzf_ integration)](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions)
  - [_Gemini_, the auto-suggestions system](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions)
  - [Syntax highlighting](https://github.com/leo-arch/clifm/wiki/Specifics#syntax-highlighting)
  - [The prompt](https://github.com/leo-arch/clifm/wiki/Customization#the-prompt)
  - [File tags](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files)
  - [_Bleach_, the filenames sanitizer](https://github.com/leo-arch/clifm/wiki/Introduction#bb-bleach)
  - [Fastback and backdir](https://github.com/leo-arch/clifm/wiki/Introduction#fastback)
  - [Remote filesystems management](https://github.com/leo-arch/clifm/wiki/Introduction#net)
  - [Light mode](https://github.com/leo-arch/clifm/wiki/Specifics#light-mode)
  - [Read-only mode](https://github.com/leo-arch/clifm/wiki/Specifics#read-only-mode)
  - [Stealth mode (incognito)](https://github.com/leo-arch/clifm/wiki/Specifics#stealth-mode)
  - [Disk usage analyzer mode](https://github.com/leo-arch/clifm/wiki/Specifics#disk-usage-analyzer)
  - [Desktop notifications](https://github.com/leo-arch/clifm/wiki/Specifics#desktop-notifications)
  - [Environment](https://github.com/leo-arch/clifm/wiki/Specifics#environment)
  - [Files](https://github.com/leo-arch/clifm/wiki/Specifics#files)
  - [Security](https://github.com/leo-arch/clifm/wiki/Specifics#security)
  - [Tiling WM's and terminal multiplexers](https://github.com/leo-arch/clifm/wiki/Specifics#a-note-on-tiling-window-managers-and-terminal-multiplexers)

- [Advanced tricks](https://github.com/leo-arch/clifm/wiki/Advanced)
  - [Fzf mode for tab completion](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions)
  - [File/image previews](https://github.com/leo-arch/clifm/wiki/Advanced#files-preview)
  - [Bulk operations](https://github.com/leo-arch/clifm/wiki/Advanced#bulk-operations)
  - [Archiving](https://github.com/leo-arch/clifm/wiki/Advanced#archives)
  - [Virtual directories](https://github.com/leo-arch/clifm/wiki/Advanced#virtual-directories)
  - [_cp_/_mv_ progress bar](https://github.com/leo-arch/clifm/wiki/Advanced#cpmv-with-a-progress-bar)
  - [Send files to Android device](https://github.com/leo-arch/clifm/wiki/Advanced#send-files-to-android-device)
  - [_Git_ integration](https://github.com/leo-arch/clifm/wiki/Advanced#git-integration)
  - [Wildcards and REGEX](https://github.com/leo-arch/clifm/wiki/Advanced#wildcards-and-regex)
  - [Multiple instances](https://github.com/leo-arch/clifm/wiki/Advanced#multiple-instances)
  - [Icons](https://github.com/leo-arch/clifm/wiki/Advanced/#icons-smirk)
  - [Customization](https://github.com/leo-arch/clifm/wiki/Customization)
    - [Interface colors](https://github.com/leo-arch/clifm/wiki/Customization#colors)
    - [The prompt](https://github.com/leo-arch/clifm/wiki/Customization#the-prompt)
    - [The file list](https://github.com/leo-arch/clifm/wiki/Customization#file-listing)
    - [Icons](https://github.com/leo-arch/clifm/wiki/Advanced#customizing-icons)
    - [Custom commands](https://github.com/leo-arch/clifm/wiki/Customization#custom-commands)
    - [Keybindings](https://github.com/leo-arch/clifm/wiki/Customization#keybindings)
    - [MIME types](https://github.com/leo-arch/clifm/wiki/Specifics#a-note-about-mime-types)
    - [Aliases](https://github.com/leo-arch/clifm/wiki/Customization#aliases)
    - [Profile and prompt commands](https://github.com/leo-arch/clifm/wiki/Customization#profile-and-prompt-commands)
  - [Plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins)
  - [CD on quit](https://github.com/leo-arch/clifm/wiki/Advanced#cd-on-quit)
  - [File picker](https://github.com/leo-arch/clifm/wiki/Advanced#file-picker)
  - [File lister (ls-mode)](https://github.com/leo-arch/clifm/wiki/Advanced#file-lister-ls-mode)
  - [File type identification (file-mode)](https://github.com/leo-arch/clifm/wiki/FastMagic#benchmarking-moira)
  - [Subshell notification](https://github.com/leo-arch/clifm/wiki/Advanced#subshell-notification)

- [Performance](https://github.com/leo-arch/clifm/wiki/Performance)
- [Troubleshooting](https://github.com/leo-arch/clifm/wiki/Troubleshooting)
- [Miscellaneous resources](https://github.com/leo-arch/clifm/wiki/Resources)

- Contributing

  - [Coding style](https://github.com/leo-arch/clifm/blob/master/src/README.md#coding-suggestions-for-clifm)
  - [Hacking](https://github.com/leo-arch/clifm/blob/master/src/README.md#3-clifms-general-code-structure)
  - [Compilation](https://github.com/leo-arch/clifm/blob/master/src/README.md#5-compilation)
  - [Improve this wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages#editing-wiki-pages)
