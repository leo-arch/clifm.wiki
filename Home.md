"Simplicity is the ultimate sophistication" (Leo Da Vinci)
<p align="center"><img src="https://i.postimg.cc/2SL9NLX2/cow.png"></p>

#### For a very quick introduction to CliFM, take a look at these [basic usage examples](https://github.com/leo-arch/clifm/wiki/Common-Operations#basic-usage-examples).

---

<p align="right"><br><i>A project that kind of bridges the gap between terminal file manager and pure cli commands.</i></p><p align="right"><a href="https://www.youtube.com/watch?v=CJmcisw9F90">Brodie Robertson</a></p>
<p align="right"><br><i>[…] I think I had been looking for something like this for a long time, and had never put it in words. I used [other file-managers] occasionally, but frequently just found myself doing most of my file administration from the CLI. I think this hits a nice sort of sweet spot right between the two. It feels less like a separate program and more like just putting your shell into "file-management mode".</i></p>
<p align="right"><a href="https://www.reddit.com/r/commandline/comments/nnj5vl/clifm_11_is_here_with_new_features_and_a_decent/gzwfm25/?context=3">Tuerda</a></p>
<!---
<p align="right"><br><i>Halfway between a shell and a TUI file manager […] Nice tool, fluid, intuitive.</i></p>
<p align="right"><a href="https://www.reddit.com/r/commandline/comments/n5j36f/clifm_the_kiss_file_manager_for_the_unix_terminal/gx5nxja/?context=3">Orduval</a></p>
--->

---

## :clipboard: Table of contents

- [Basics](https://github.com/leo-arch/clifm/wiki/Introduction)
  - [What is _CliFM_?](https://github.com/leo-arch/clifm/wiki/Introduction#what-is-clifm)
  - [Is it for me?](https://github.com/leo-arch/clifm/wiki/Introduction#should-i-try-clifm)
  - [Main design and goals](https://github.com/leo-arch/clifm/wiki/Introduction#main-design-and-goals)
  - [Installation](https://github.com/leo-arch/clifm/wiki/Introduction#installation)
  - [Getting help](https://github.com/leo-arch/clifm/wiki/Introduction#getting-help)
  - [Interface](https://github.com/leo-arch/clifm/wiki/Introduction#interface)
  - [Configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file)
  - [Command line options](https://github.com/leo-arch/clifm/wiki/Introduction#command-line-options)
  - [Commands](https://github.com/leo-arch/clifm/wiki/Introduction#commands-short-summary)
  - [Keybindings](https://github.com/leo-arch/clifm/wiki/Introduction#keybindings)
  - [Common operations](https://github.com/leo-arch/clifm/wiki/Common-Operations)
    - [Navigation](https://github.com/leo-arch/clifm/wiki/Common-Operations#navigation)
    - [Basic file operations](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-operations)
    - [Selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection)
    - [Search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching)
    - [Bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks)
    - [Trash](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files)
    - [Archives](https://github.com/leo-arch/clifm/wiki/Advanced#archives)
    - [File details](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-details)

- [_CliFM_ specifics](https://github.com/leo-arch/clifm/wiki/Specifics)
  - [Security](https://github.com/leo-arch/clifm/wiki/Specifics#security)
  - [The prompt](https://github.com/leo-arch/clifm/wiki/Customization#the-prompt)
  - [Directory jumper](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-str--jo-num-je)
  - [Resource opener](https://github.com/leo-arch/clifm/wiki/Specifics#resource-opener)
  - [Remote file systems management](https://github.com/leo-arch/clifm/wiki/Introduction#net-name-edit-m-mount-name-u-unmount-name)
  - [TAB completion](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions)
  - [Auto-suggestions](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions)
  - [Syntax highlighting](https://github.com/leo-arch/clifm/wiki/Specifics#syntax-highlighting)
  - [Actions](https://github.com/leo-arch/clifm/wiki/Specifics#actions)
  - [Autocommands](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands)
  - [File tags](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files)
  - [File names cleaner](https://github.com/leo-arch/clifm/wiki/Introduction#bb-bleach-elnfile--n)
  - [Backdir](https://github.com/leo-arch/clifm/wiki/Introduction#bd-name)
  - [Workspaces](https://github.com/leo-arch/clifm/wiki/Specifics#workspaces)
  - [Profiles](https://github.com/leo-arch/clifm/wiki/Specifics#profiles)
  - [Light mode](https://github.com/leo-arch/clifm/wiki/Specifics#light-mode)
  - [Stealth mode](https://github.com/leo-arch/clifm/wiki/Specifics#stealth-mode)
  - [Disk usage analyzer](https://github.com/leo-arch/clifm/wiki/Specifics#disk-usage-analyzer)
  - [Desktop notifications](https://github.com/leo-arch/clifm/wiki/Specifics#desktop-notifications)
  - [Environment](https://github.com/leo-arch/clifm/wiki/Specifics#environment)
  - [Files](https://github.com/leo-arch/clifm/wiki/Specifics#files)
  - [Tiling WM's and terminal multiplexers](https://github.com/leo-arch/clifm/wiki/Specifics#a-note-on-tiling-window-managers-and-terminal-multiplexers)

- [Advanced tricks](https://github.com/leo-arch/clifm/wiki/Advanced)
  - [FZF mode for TAB completion](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions)
  - [Plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins)
  - [Files preview](https://github.com/leo-arch/clifm/wiki/Advanced#files-preview)
  - [Icons](https://github.com/leo-arch/clifm/wiki/Advanced/#icons-smirk)
  - [Customization](https://github.com/leo-arch/clifm/wiki/Customization)
    - [Colors](https://github.com/leo-arch/clifm/wiki/Customization#colors)
    - [Prompt](https://github.com/leo-arch/clifm/wiki/Customization#the-prompt)
    - [Files list](https://github.com/leo-arch/clifm/wiki/Customization#files-listing)
    - [Icons](https://github.com/leo-arch/clifm/wiki/Advanced#customizing-icons)
    - [Keybindings](https://github.com/leo-arch/clifm/wiki/Customization#keybindings)
    - [Aliases](https://github.com/leo-arch/clifm/wiki/Customization#aliases)
    - [Profile and prompt commands](https://github.com/leo-arch/clifm/wiki/Customization#profile-and-prompt-commands)
  - [Virtual directories](https://github.com/leo-arch/clifm/wiki/Advanced#virtual-directories)
  - [cp/mv progress bar](https://github.com/leo-arch/clifm/wiki/Advanced#cpmv-with-a-progress-bar)
  - [Send files to Android device](https://github.com/leo-arch/clifm/wiki/Advanced#send-files-to-android-device)
  - [Git integration](https://github.com/leo-arch/clifm/wiki/Advanced#git-integration)
  - [Wildcards and REGEX](https://github.com/leo-arch/clifm/wiki/Advanced#wildcards-and-regex)
  - [Multiple instances](https://github.com/leo-arch/clifm/wiki/Advanced#multiple-instances)
  - [Files filters](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters)
  - [CD on quit](https://github.com/leo-arch/clifm/wiki/Advanced#cd-on-quit)
  - [File picker](https://github.com/leo-arch/clifm/wiki/Advanced#file-picker)
  - [Files lister (ls-mode)](https://github.com/leo-arch/clifm/wiki/Advanced#files-lister-ls-mode)
  - [Subshell notification](https://github.com/leo-arch/clifm/wiki/Advanced#subshell-notification)
  - [Bulk rename](https://github.com/leo-arch/clifm/wiki/Advanced#bulk-rename)
  - [Archiving](https://github.com/leo-arch/clifm/wiki/Advanced#archives)

- [Performance](https://github.com/leo-arch/clifm/wiki/Performance)
- [Troubleshooting](https://github.com/leo-arch/clifm/wiki/Troubleshooting)
- [Miscellaneous resources](https://github.com/leo-arch/clifm/wiki/Resources)

- Contributing

  - [Coding style](https://github.com/leo-arch/clifm/blob/master/src/README.md#coding-suggestions-for-clifm)
  - [Hacking](https://github.com/leo-arch/clifm/blob/master/src/README.md#3-clifms-general-code-structure)
  - [Compilation](https://github.com/leo-arch/clifm/blob/master/src/README.md#5-compilation)
  - [Improve this wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages#editing-wiki-pages)
  - [Translate _CliFM_]()
