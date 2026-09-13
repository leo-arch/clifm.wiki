# Introduction

## Table of contents
* [What is **clifm**?](#what-is-clifm)
* [Supported platforms](#supported-platforms)
* [Is it for me?](#is-clifm-for-me)
* [Main design and goals](#main-design-and-goals)
* [Dependencies](#runtime-dependencies)
* [Installation](#installation)
* [Getting help](#grey_question-getting-help)
* [Interface](#interface)
* [Command-line options](#command-line-options)
* [Command-line expansions](#command-line-expansions)
* [Commands: Short summary](#commands-short-summary)
* [Commands: Detailed description](#commands-detailed-description)
* [Keybindings](#keybindings)

---

## What is **clifm**?

First and foremost, **_clifm_ is not a shell**, and should not be used as a shell: that is what a proper shell is intended for. **_Clifm_ is a file manager** and is intended to be used to perform operations on files, just like any other file manager.

This said, why is **clifm** different from any other file manager?

| Command-line interface (CLI) | Text-based user interface (TUI) |
| --- | --- |
![CLI](https://i.postimg.cc/mgWChcgd/cli.png) | ![TUI](https://i.postimg.cc/fLy01m8b/tui.png) |

As its name suggests, **clifm** is a **C**ommand **L**ine **I**nterface **F**ile **M**anager desgined for the Unix terminal.<sup>1</sup>

While there is no general agreement regarding the distinction between CLI and TUI interfaces,<sup>2</sup> we can stick to the following brief explanation in order to understand what **clifm** is.

The difference between these two kinds of interfaces relies basically on the way the user interacts with the program, and ultimately, with the resources the program is able to handle (in our case, the file system): 

* A [TUI program](https://en.wikipedia.org/wiki/Text-based_user_interface) (_aka_ text-menu driven or curses-based interface) provides the user a semi-graphical interface (as described by the [Debian Wiki](https://wiki.debian.org/UserInterface?highlight=%28CategoryCommandLineInterface%29)). By means of this interface the user interacts with the program mainly via text menus (controlled usually via the arrow keys and the mouse) and keyboard shortcuts. [Midnight Commander](https://midnight-commander.org/), a Unix clone of the archetypal [Norton Commander](https://en.wikipedia.org/wiki/Norton_Commander), is one of the most iconic TUI programs.

* [CLI programs](https://en.wikipedia.org/wiki/Command-line_interface) use a command interpreter (or shell) to receive commands entered by the user and then execute the corresponding actions: the user-program interaction is made entirely via text. In other words, a CLI program is a [REPL](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop). The basic structure is always the same: **R**ead (user input via a command line), **E**valuate/Execute the command, **P**rint the results, **L**oop (start all over again).<sup>3</sup> Your everyday shell (say Bash, ZSH or Fish) is such a REPL or command-line program.

Now, whenever we think of terminal file managers, we just do not think of a command-line interface, but rather of a TUI; and the reason is quite simple: because *in fact*, almost all, if not all, terminal file managers happen to be TUI programs. The Norton Commander style is the _de facto_ standard for file-manager design in the Unix world.<sup>4</sup> But this does not imply at all that these notions are actually the same thing; terminal file managers are not necessarily TUI programs.

The dominance of the Norton Commander style is not, in a strict sense, optimal, since it does not play well with the typical command-line workflow of Unix environments. This dominance is largely a result of historical precedence and a continuous incremental evolution grounded on this specific paradigm. There is definitely room for alternative paradigms. And **clifm**, with its shell-like commands and a purer command-line ethos, is one such alternative: a truly command-line interface file manager that, as such, **never hides the command line**, but works along with it extending its capabilities: [bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks), [file selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection), [tags](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files), [file filters](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters), [file previews](https://github.com/leo-arch/clifm/wiki/Advanced#files-preview), [bulk rename](https://github.com/leo-arch/clifm/wiki/Advanced#bulk-operations), [directory jumper](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-je), [autocommands](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands), [auto-cd and auto-open](https://github.com/leo-arch/clifm/wiki/Introduction#filedir), [profiles](https://github.com/leo-arch/clifm/wiki/Specifics#profiles), [workspaces](https://github.com/leo-arch/clifm/wiki/Specifics#workspaces), [trash system](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files), [file opener](https://github.com/leo-arch/clifm/wiki/Common-Operations#opening-files), [git integration](https://github.com/leo-arch/clifm/wiki/Advanced#git-integration), [plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins), and more.

Briefly put, **clifm** feels less like a program running on top of the shell and more like this very shell put into file management mode: it is indeed a **full-featured CLI file manager for the terminal**.

Why do we want a command-line file manager? Kernighan and Pike stated once: "The power of a system comes more from the relationships among programs than from the programs themselves."<sup>5</sup> In other words, **the power of Unix comes not from the TUI, even less from the GUI, but from the shell, from the command line**. Therefore, a file manager entirely based on the command line is no doubt an advantageous way of managing files in a Unix environment.

This is our motto indeed: **Stick to the CLI!**

<p align="center"><img src="https://i.postimg.cc/BZMv62VP/interface1-7-5.png"></p>


<sup>1</sup> **Clifm** was born sometime in 2015 and first made publicly available on September 8, 2016, as a [Bash script](https://github.com/leo-arch/clifm-bash). Development of the C port (and the complete abandonment of the previous Bash version) started on February 19, 2018. Version 1.0 (Mario) was released on April 10, 2021.

<sup>2</sup> Take a look at the [resources page](https://github.com/leo-arch/clifm/wiki/Resources#gui-tui-and-cli).

<sup>3</sup> It is in this sense that Aanand Prasad _et al_ state that the metaphor ruling CLI programs is the **conversation**. See their excellent [Command-Line-Interface Guidelines](https://clig.dev).

<sup>4</sup> Some TUI file managers allow the user to invoke a built-in shell (or CLI) to run shell commands. However, precisely because it needs to be invoked first, the command line is here normally hidden. This is why a CLI workflow do not play well with TUI applications: the command line, if present at all, is there only indirectly, as a secondary feature. With **clifm**, by contrast, the command line is always already there. In [this link](https://github.com/leo-arch/clifm/wiki/Resources#nix-terminal-file-managers) you will find a list of sites reviewing some of the most popular file managers for the Unix terminal.

<sup>5</sup> _The Unix Programming Environment_, Prentice-Hall, 1984, p. viii. Cf. pp. 71, 100, and 170 as well. You can also take a look at [this excellent article](http://etutorials.org/linux+systems/red+hat/chapter+13.+advanced+shell+usage+and+shell+scripts/13.1+the+power+of+the+unix+shell/). About the advantages of the CLI see also [this Debian wiki article](https://wiki.debian.org/CommandLine?highlight=%28CategoryCommandLineInterface%29).

---

## Supported platforms

[These operating systems and CPU architectures are supported](https://github.com/leo-arch/clifm#support)

---

## Is **clifm** for me?

The answer is quite straightforward: it all depends on your needs. However, you might want to consider the following points:

Reasons to avoid **clifm**:

* I'm a Windows user (don't even know what I'm doing here)

* I'm a GUI user: the command line is just not for me

* My current file manager does everything I need and in the way I want

* I'm a power user who sticks 100% to shell commands: to manage my files I only need a regular shell and regular shell commands (like `ls`, `mv`, `cp`, `rm`, and so on)

* I don't like new stuff: old, venerable programs are enough for me

* **Clifm** is a horrible name (and nobody wants to use a program with a horrible name)

Who is **clifm** aimed to then?

* If your workflow is mainly based on the command line, then a command-line file manager is naturally a coherent choice. There is no need to hide it: **clifm** is mainly aimed to advanced, power users, programmers, and system administrators who perform most (if not all) of their work in the command line.

---

## Main design and goals

### Design decisions

* The main key to **clifm**'s design is, as you can guess, the decision **not to rely on the TUI (curses-based interface)**. Do we avoid the TUI because it is bad? **not at all**. The TUI is in fact an amazing interface, and TUI file managers are just great. We decided to leave this interface aside mainly because of two reasons: 1) a non-TUI, purely CLI file manager simply deserves to exist, and 2) we just love the command line, as simple as that. After all, Unix and FLOSS is the land of freedom, and freedom implies choices, and choices imply alternatives.

* So, without the TUI, the question is: how do we access files? The obvious answer is: "Like in the shell, via filenames." But there's still another option: numbers, that is to say, numbers corresponding to each listed filename: it is easier to type just `1` than an entire filename. This is what we call [ELN](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns), namely, `Entry List Number`. And thereby, the TUI was replaced by **a fully command-line interface using both filenames and ELNs**.

* In a purely command-line environment we can only type commands; and that's what we did. But in order to make our commands easy and fast we needed to implement really [short commands](https://github.com/leo-arch/clifm/wiki/Introduction#commands-short-summary), ideally one character long (most of them however supporting also a long alternative). Some [keybindings](https://github.com/leo-arch/clifm/wiki/Introduction#keybindings) ended up being useful too.

* But typing could be cumbersome and tricky sometimes, specially when it comes to long filenames or paths. The same goes for numbers (or ELNs): is this number really the number of the file I want? To address this issue, we developed a [completion/expansion](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-and-completions) and a Fish-like [autosuggestions](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions) system based on [readline(3)](https://linux.die.net/man/3/readline). And do not think we didn't try alternatives to readline ([editline](https://github.com/troglobit/editline), [linenoise](https://github.com/antirez/linenoise)). But for better or worse readline is the most complete line editing library out there, and since we rely 100% on the command line, we really need this powerful library.

### Goals

* [Keep it short and simple](https://en.wikipedia.org/wiki/KISS_principle); do whatever needs to be done in the easiest and shortest way. Overcomplexity is not allowed. **Clifm** wants **simplicity**. As a matter of fact, you can start using **clifm** without the need to learn anything new: the usual shell commands will just work. As you use it, however, you will quickly learn what else it has to offer.

* **Speed and performance**: We aimed most of our programming abilities at ensuring the best possible [performance](https://github.com/leo-arch/clifm/wiki/Performance). We wanted a really fast and lightweight file manager. Speed and performance is perhaps the main consequence of simplicity.

* **Power, features, and extensibility**: A file manager that can perform only basic file operations is just half file manager. If not a file manager, what is supposed to perform the remaining, non-basic file operations? **Clifm** is intended to be thus a full-featured file manager. \
However, this imposed a challenge on us: how to remain fast and simple and, at the same time, provide advanced features? Some of these features (like the jump function or the suggestions system) are built into the source code (for performance reasons), and others are implemented externally, so to say, via a simple plugins system, in order not to over complicate and overload what should remain as simple as possible. This plugins system is what makes **clifm** a flexible and extensible file manager.

* **Customization**: Customization is not really a need, or at least, not a program's need. It is however more like a good and friendly gesture towards the user. The ability to make the program fit my needs and preferences, to adapt it to my own system and environment, the ability to play and tinker with the program, is something that, for very good reasons, users really appreciate. The more a program is "mine", the less alien it feels to me. And after all, every piece of (free) software is (or at least should be) aimed at the users.

* **Portability**: Portability is also important to us. We try to keep **clifm** running on as many operating systems/CPU architectures as possible. Currently tested and running flawlessly on [these platforms](https://github.com/leo-arch/clifm#support).

* **Privacy and security**: Zero data collection. By itself, **clifm** will never submit any data over the Internet, simply because it's not connected to the outside world at all. You can even run incognito via the [stealth mode](https://github.com/leo-arch/clifm/wiki/Specifics#stealth-mode), or just disable commands history by entering `history off`. Concerned about security? We too. Take a look at our [security section](https://github.com/leo-arch/clifm/wiki/Specifics#security). 

* **Code quality**: Though perfect, bug-free code is nearly impossible, we do try to do our best in this field. Consult our [code quality standards](https://github.com/leo-arch/clifm/tree/master/src#2-code-quality) for more details.

* Needles to say, to build **a friendly, collaborative community** around **clifm** is one of our main aims.

---

## Runtime dependencies

This is the list of external applications used by **clifm**.

| Utility | Operation | Install reason |
| --- | --- | --- |
| cp, mv, rm | [Basic operations](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-operations) | Required |
| advcpmv, [wcp](https://github.com/wheybags/wcp), rsync | [Copy, move with progress bar](https://github.com/leo-arch/clifm/wiki/Advanced#cpmv-with-a-progress-bar) | Optional |
| $CLIFM_SHELL \| $SHELL \| sh | Shell commands | Optional |
| 7z, mount, dd, mkisofs, zstd, atool, archivemount | [Archiving](https://github.com/leo-arch/clifm/wiki/Advanced#archives) | Optional |
| vlock (Linux) \| bashlock (macOS) \| lock(1) (BSD) \| peaclock (Haiku) | Lock terminal (<kbd>Alt+o</kbd>) | Optional |
| udevil \| udiskctl | [(Un)mount removable devices](https://github.com/leo-arch/clifm/wiki/Introduction#media) | Optional |
| rsync | [Duplicate files](https://github.com/leo-arch/clifm/wiki/Introduction#d-dup) | Optional |
| find | [Recursive search](https://github.com/leo-arch/clifm/wiki/Common-Operations#searching) | Optional |
| man | Quick manpage access (<kbd>F1</kbd>-<kbd>F3</kbd>) | Optional |
| fzf \| [fnf](https://github.com/leo-arch/fnf) \| smenu | [Tab completion](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion) | Optional<sup>1</sup> |
| | [Plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins) | Optional<sup>2</sup> |
| | [File opener](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener) | Optional<sup>2</sup> |

<sup>1</sup> Though optional, `fzf` is highly recommended, as is tightly integrated into **clifm** (including file/image previews). Minimum required version 0.18.0.

<sup>2</sup> Applications used here are user dependent and thoroughly configurable.

---

## Installation

<!---
**1**. Linux users do not need to compile/install anything: just download the [AppImage file](https://github.com/leo-arch/clifm/releases/download/v1.7/clifm-1.7-x86_64.AppImage) from the [Releases section](https://github.com/leo-arch/clifm/releases), make it executable, and run it, that's all. \
**Note**: Only available since version `1.7`.
--->

**1**. [From a package manager](https://repology.org/project/clifm/versions).

**Note**: For Archlinux users, the latest released version ([clifm](https://aur.archlinux.org/packages/clifm)), just as a binary version ([clifm-bin](https://aur.archlinux.org/packages/clifm-bin)), the development version ([clifm-git](https://aur.archlinux.org/packages/clifm-git)), and a version with Nerdfonts icons support ([clifm-nerd](https://aur.archlinux.org/packages/clifm-nerd)), is available in the AUR. Binary packages can also be found in the following unofficial repositories: [chaotic-aur](https://github.com/chaotic-aur), [andontie-aur](https://aur.andontie.net/), and [TheRepoClub](https://arch.linuxrepos.org).

**2**. [Binary packages](https://software.opensuse.org//download.html?project=home%3Aarchcrack&package=clifm) for some of the major Linux distributions (Archlinux, CentOS, Debian, Fedora, OpenSUSE, and Ubuntu) are available via the OpenSUSE Build System. 

**3**. For x86_64 systems, the binary package can also be installed via [AM](https://github.com/ivan-hc/AM) as follows:

```sh
am -i clifm
```

## Compiling/installing from source

If you prefer to build and install the package yourself (it should take less than a minute), or if you want to try the latest version, or if there is no binary package available for your OS/distribution, follow these steps.

### 1. Satisfy build dependencies

Install the following build dependencies using the package manager provided by your OS/distribution:

| Package(s) | Operating system | Install reason |  Description |
| --- | --- | --- | --- |
| `git`, `make`, `gcc` / `clang` | | Compilation | |
| `coreutils` | | Base | [Basic file operation commands](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-operations) |
| `libcap`, `acl`, `readline`, `file` | _Archlinux_-based | Base | |
| `acl-dev`, `file-dev`, `gettext-tiny-dev`, `libcap-dev`, `readline-dev`, `musl-dev` | _Alpine_ | Base | |
| `acl-devel`, `file-devel`, `libcap-devel`, `readline-devel`, `musl-devel` | _Void_ | Base | |
| `libcap-dev`, `libacl1-dev`, `libreadline-dev`, `libmagic-dev` | _Debian/Ubuntu_-based | Base | |
| `libcap-devel`, `libacl-devel`, `readline-devel`, `file-devel` | _Fedora_ / _RHEL_ / _CentOS_ | Base | |
| `libcap-devel`, `acl-devel`, `readline-devel`, `file-devel` | _OpenSUSE_ | Base | |
| `sys-libs/libcap`, `sys-libs/readline`, `sys-apps/acl`, `sys-apps/file` | _Gentoo_-based | Base | |
| `devel/gettext-runtime`, `devel/readline`, `file` | _FreeBSD_ | Base | |
| `gettext`, `readline`, `file` | _NetBSD_ | Base | |
| `gettext-runtime`, `readline`, `libmagic` | _OpenBSD_ | Base | |
| `readline`, `magic` | _Solaris/Illumos_ | Base | Both Solaris 10 and Openindiana ship an outdated version of readline, which migh cause some issues with the prompt. Consult the [troubleshooting section](https://github.com/leo-arch/clifm/wiki/Troubleshooting#warning-prompt). |
| `gettext_libintl_devel`, `readline_devel`, `file_devel` | _Haiku_ | Base | |
|  `libcap`, `libacl`, `readline`, `file` | _Termux_ | Base | |
|  `gcc-g++`, `git`, `make`, `file-devel`, `gettext-devel`, `libreadline-devel`, `file-devel` | _Cygwin_ | Compilation/Base | For MinGW specific instructions see [this issue](https://github.com/leo-arch/clifm/issues/162) |
| `MacPorts`, `gmake`, `gettext`, `readline`, `libmagic` | _macOS_ | Compilation/Base | |
| `atool`, `archivemount`, `p7zip`, `cdrtools` / `cdrkit` | | Optional | [Archiving and compression support](https://github.com/leo-arch/clifm/wiki/Advanced#archives) |
| [icons-in-terminal](https://github.com/sebastiencs/icons-in-terminal) / [Nerd Fonts](https://www.nerdfonts.com/) | | Optional | [Icons support](https://github.com/leo-arch/clifm/wiki/Advanced/#icons-smirk) |
| [fzf](https://github.com/junegunn/fzf) / [smenu](https://github.com/p-gen/smenu) / [fnf](https://github.com/leo-arch/fnf) | | Optional | [Alternative modes for tab completion](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion). FZF is used by several [plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins) |
| `udevil` / `udisks2` | | Optional (Linux only) | Mount/unmount local filesystems without password (via the [`media` command](https://github.com/leo-arch/clifm/wiki/Introduction#media)) |

### 2. Compile and install

<!---
#### :small_blue_diamond: a. Arch Linux

You'll find the corresponding packages in the AUR: the [stable](https://aur.archlinux.org/packages/clifm) and the [development](https://aur.archlinux.org/packages/clifm-git) version. 

Of course, you can also build and install the package using the [PKGBUILD file](https://aur.archlinux.org/cgit/aur.git/tree/PKGBUILD?h=clifm):

```sh
sudo pacman -Syu libcap acl readline file
mkdir -p build/clifm
cd build/clifm
wget -O PKGBUILD https://aur.archlinux.org/cgit/aur.git/plain/PKGBUILD?h=clifm
makepkg -si
```

#### :small_blue_diamond: b. Other Linux distributions, FreeBSD, NetBSD, and OpenBSD

First, make sure [dependencies](#1-satisfy-dependencies) are met.

Now clone the repository, cd to the `clifm` directory, and run **make**(1):
--->

#### :small_blue_diamond: a. Linux/BSD

```sh
git clone https://github.com/leo-arch/clifm.git
cd clifm
sudo make install
```

To uninstall the package run

```sh
sudo make uninstall
```

**NOTE**: If running on OpenBSD, you probably need to replace `sudo` by `doas`.

#### :small_blue_diamond: b. Solaris/Illumos

```sh
git clone https://github.com/leo-arch/clifm.git
cd clifm
sudo gmake -f misc/solaris/Makefile install
```
To uninstall the package run

```sh
sudo gmake -f misc/solaris/Makefile uninstall
```

#### :small_blue_diamond: c. Termux

```sh
pkg install libcap libacl readline file
git clone https://github.com/leo-arch/clifm.git
cd clifm
make -f misc/termux/Makefile install
```

To uninstall the package run

```sh
make -f misc/termux/Makefile uninstall
```

#### :small_blue_diamond: d. Cygwin

1. Install the following packages: `gcc-g++`, `git`, `make`, `file-devel`, `gettext-devel`, `libreadline-devel`, and `file-devel`.

2. Run these commands:

```sh
git clone https://github.com/leo-arch/clifm.git
cd clifm
make -f misc/cygwin/Makefile install
```

To uninstall the package run

```sh
make -f misc/cygwin/Makefile uninstall
```
**Note**: The `fzf` package provided by Cygwin is quite outdated. If you cannot install the latest version, try one of the [alternative tab completion modes](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion): `standard`, `smenu`, or `fnf`.


#### :small_blue_diamond: e. Haiku

```sh
pkgman install gettext readline7 readline7_devel file_devel
git clone https://github.com/leo-arch/clifm.git
cd clifm
make -f misc/haiku/Makefile install
```

To uninstall the package run

```sh
make -f misc/haiku/Makefile uninstall
```

#### :small_blue_diamond: f. macOS

If you experience any problem with [homebrew](https://formulae.brew.sh/formula/clifm), there are a few altenative methods:

#### a. MacPorts

1. Install MacPorts from https://www.macports.org/
2. Install **clifm**:

```
sudo port install clifm
```

#### b. From source

See https://github.com/leo-arch/clifm/issues/183#issuecomment-1364012608.

---

### Custom installation directory

By default, files are installed in `/usr/local`.<sup>1</sup> To install somewhere else you can pass a different path to `make` via `PREFIX`. For example, Archlinux installs binaries in `/usr/bin` instead of `/usr/local/bin`. In this case, run `make` as follows:

```sh
make PREFIX=/usr install
```

<sup>1</sup> In Termux it is rather `/data/data/com.termux/files/usr`.

---

### Manual compilation

If you are a real DIY and prefer to skip the Makefile automation using some compiler like `gcc` or `clang`, or if you want to compile some feature in-out, take a look at the [compilation page](https://github.com/leo-arch/clifm/blob/master/src/README.md#4-compilation).

---

## :grey_question: Getting help

There are several ways of getting help in **clifm**.

First and foremost, consult the [manpage](https://github.com/leo-arch/clifm/blob/master/misc/clifm.1.pdf) as usual:

```sh
man clifm
```

The following commands/keybindings are also available:

| Command / Keybinding | Action |
| --- | --- |
| `?` / `help` | Print some basic usage examples |
| `cmd<TAB>` | Get the list of available commands together with a brief description |
| `help TOPIC` | Get help for a given topic. Type `help <TAB>` to get a list of available help topics |
| CMD `-h` / `--help` | Access the help section for the command `CMD` |
| <kbd>F1</kbd> | Access the manpage (the complete description/help is here) |
| <kbd>F2</kbd> | Jump to the **COMMANDS** section in the manpage |
| <kbd>F3</kbd> | Jump to the **KEYBOARD SHORTCUTS** section |

A convenient way of getting comprehensive information about **clifm** commands is via the `ih` action, bound by default to the interactive help plugin ([ihelp.sh](https://github.com/leo-arch/clifm/blob/master/plugins/ihelp.sh)).

Type `ih` to run the plugin (it depends on [FZF](https://github.com/junegunn/fzf)) and select the command you want to obtain information about.

---

## Interface

![interface](https://i.postimg.cc/Y0kjMF3g/interface-description.png)

**EDIT**: Messages, trash, and selected files indicators include now a counter indicating the number of items of the corresponding function. For example, if you selected 13 files, you'll see `*13`, and if you trashed 3 files, you'll see `T3`. 

Though this is the default interface, it could be heavily customized. Consult the [customization page](https://github.com/leo-arch/clifm/wiki/Customization).

---

## Command-line options

### Positional parameters

If you specify a directory as the first non-option parameter, **clifm** will start in that directory. Subsequent directory names are used to initialize subsequent workspaces. For example, the command `clifm /etc ~/Downloads` instructs **clifm** to start in the `/etc` directory (in the first workspace) and to set the second workspace to `~/Downloads`.

If no workspace is specified, **clifm** will use the first workspace by default. To start in a specific workspace use the `-w` option followed by the workspace number. For instance, `clifm -w4 /etc ~/Downloads` will start **clifm** in the `/etc` directory within workspace 4, setting the workspace 5 to `~/Downloads`.

If no positional parameter is provided and the `-w` option is not used, **clifm** will start by default in the last visited directory (and in the last active workspace). You can disable this behavior by using the `--no-restore-last-path` option, in which case the current directory will be used as starting path and all workspaces will be unset.

> [!NOTE]
> Prior to version 1.24.7, only a single positional parameter is supported.

> [!IMPORTANT]
> If compiled in POSIX mode, the below list of options does not apply. In this case, run `clifm -h` to get the actual list of command-line options. (To make sure run `clifm -v`: if compiled in POSIX mode the version number is followed by "-POSIX").

| Short | Long | Description |
| --- | --- | --- |
| `-1` | `--oneline` | List one file per line (before 1.28.9, this option was named `--no-columns`). |
| `-a` | `--show-hidden[=VAL]` | Show hidden files. Since version 1.24.5, this option accepts the following optional parameters: `first`, `last`, `true`, and `false`. If no value is specified, it defaults to `true`. |
| `-A` | `--no-hidden` | Do not show hidden files (same as `--show-hidden=false`). |
| `-b` | `--bookmarks-file=FILE` | Specify an alternative [bookmarks file](https://github.com/leo-arch/clifm/wiki/Specifics#bookmarks-file). |
| `-c` | `--config-file=FILE` | Specify an alternative [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file). |
| `-D` | `--config-dir=DIR` | Use `DIR` as an alternative configuration directory. If configuration files do not already exist, they will be created anew in `DIR`. |
| `-e` | `--no-eln` | Do not print [ELNs](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns). |
| `-E` | `--eln-use-workspace-color` | ELNs use the current workspace color. |
| `-f` | `--group-dirs=MODE` | Group directories according to `MODE`: `first` (before files), `last` (after files), or `false` (do not group directories at all). **Note**: This option is available since version 1.28.11. In previous versions, `-f,--dirs-first` and `-F,--no-dirs-first` were available. |
| `-g` | `--pager` | Enable [Mas](https://github.com/leo-arch/clifm/wiki/Introduction#pg-pager), the file list pager. |
| `-G` | `--no-pager` | Disable the [pager](https://github.com/leo-arch/clifm/wiki/Introduction#pg-pager) (default). |
| `-h` | `--help` | Print a help summary and exit (for the complete help consult the manpage). |
| `-H` | `--horizontal-list` | List files horizontally instead of vertically. |
| `-i` | `--ignore-case` | Ignore case distinctions in names (default). For the file list, use `--sort` instead. **Note**: Before 1.28.12 this option was named `--no-case-sensitive`. |
| `-I` | `--no-ignore-case` | Do not ignore case distinctions. **Note**: Before 1.28.12 this option was named `--case-sensitive`. |
| `-k` | `--keybindings-file=FILE` | Specify an alternative [keybindings](https://github.com/leo-arch/clifm/wiki/Customization#keybindings) file. |
| `-l` | `--long-view` | Display extended file metadata next to filenames ([long view](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-details)). |
| `-L` | `--dereference` | Follow symbolic links when listing files.<sup>1</sup> |
| `-m` | `--dirhist-map` | Enable the directory history map. |
| `-o` | `--autols` | `cd` lists files automatically (default). |
| `-O` | `--no-autols` | `cd` does not list files automatically (just like the shell `cd` command). |
| `-P` | `--profile=PROFILE` | Run under the [profile](https://github.com/leo-arch/clifm/wiki/Specifics#profiles) PROFILE. |
| `-r` | `--no-refresh-on-emtpy-line` | Do not refresh the current list of files when pressing <kbd>Enter</kbd> on an empty line. |
| `-s` | `--splash` | Display the splash screen at startup. Tip: A custom splash screen can be set using the [profile file](https://github.com/leo-arch/clifm/wiki/Specifics#profile-file). |
| `-S` | `--stealth-mode` | Run in [incognito/private mode](https://github.com/leo-arch/clifm/wiki/Specifics#stealth-mode). |
| `-t` | `--disk-usage-analyzer` | Run in [disk usage analyzer mode](https://github.com/leo-arch/clifm/wiki/Specifics#disk-usage-analyzer). |
| `-T` | `--trash-dir=DIR` | Use `DIR` as an alternative trash directory. |
| `-v` | `--version` | Show version details and exit. |
| `-w` | `--workspace=NUM` | Start in [workspace](https://github.com/leo-arch/clifm/wiki/Specifics#workspaces) `NUM`. |
| `-x` | `--no-ext-cmds` | Disallow the use of external, shell commands. |
| `-y` | `--light-mode` | Run in [light mode](https://github.com/leo-arch/clifm/wiki/Specifics#speed-and-performance) to get some extra speed. |
| `-z` | `--sort=METHOD` | Sort files by [METHOD](https://github.com/leo-arch/clifm/wiki/Introduction#st-sort). Example: `--sort=inode`. |
| | `--bell=STYLE` | Set the terminal bell style, where STYLE is one of: `0` = none, `1` = audible, `2` = visual (requires readline >= 8.1), `3` = flash. Defaults to `2`, and, if not possible, `0`. |
| | `--cd-on-quit` | Write last visited path to `$XDG_CONFIG_HOME/clifm/.last` to be later accessed by a [shell function](https://github.com/leo-arch/clifm/wiki/Advanced#cd-on-quit). |
| | `--color[=WHEN]` | When to colorize output (`auto`, `always`, `never`). If WHEN is omitted, `auto` is assumed. In `auto` mode, **clifm** emits color codes only when standard output is connected to a terminal. This option is available since 1.28.11 (in previous versions, only `--no-color`, now deprecated, was available)<sup>2</sup>. |
| | `--color-scheme=NAME` | Use the [color scheme](https://github.com/leo-arch/clifm/wiki/Customization#colors) named `NAME`. |
| | `--colorize-symlinks-as-target` | Colorize symbolic links using the color of the target file. |
| | `--data-dir=DIR` | Load data files, such as plugins, color schemes, and default configuration files, from `DIR`. Usually, this directory is `/usr/local/share` or `/usr/share`. |
| | `--desktop-notifications[=STYLE]` | Set the [desktop notifications](https://github.com/leo-arch/clifm/wiki/Specifics#desktop-notifications) style. Supported values: `kitty`, `system` or `false` (prior to version 1.23.4, this option takes no value and defaults to `system`). |
| | `--disk-usage` | Show disk usage of the filesystem where the current directory resides, in the form `FREE/TOTAL (FREE %) TYPE DEVICE`. |
| | `--total-size` | Display recursive directory sizes ([long view](https://github.com/leo-arch/clifm/wiki/Common-Operations#file-details)/`--stat` only). Before 1.28.11, this option was named `--full-dir-size`. |
| | `--fuzzy-algo` | Fuzzy matching algorithm: either `1` (faster, but not Unicode aware) or `2` (slower, Unicode aware). Defaults to `2`. |
| | `--fuzzy-matching` | Enable fuzzy matching for filename/path completions and suggestions. |
| | `--fzfpreview-hidden` | Enable [file previews for tab completion](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun) (fzf mode only) with the preview window hidden (toggle it via <kbd>Alt+p</kbd>). |
| | `--icons` | Enable [icons](https://github.com/leo-arch/clifm/wiki/Advanced#icons-smirk). |
| | `--icons-use-file-color` | Icon colors follow the corresponding file color (only if compiled with icons-in-terminal or nerd-fonts support). |
| | `--int-vars` | Enable the use of internal variables. |
| | `--kitty-keys` | (Since 1.24.3) Ask the terminal to use the Kitty Keyboard Protocol. For  more information consult the [Kitty Keyboard Protocol](https://github.com/leo-arch/clifm/wiki/Customization#kitty-keyboard-protocol-support) section. |
| | `--list-and-quit` | List files and quit. For example: `clifm --list-and-quit /media`. |
| | `--ls` | Same as `--list-and-quit`. Since 1.28.15, this option implies: `--no-clear-screen`, `--no-eln`, `--no-classify`, `--show-hidden=false`, `--group-dirs=false`, `--no-dereference`, `--sort=name`,  and `--names-last`. |
| | `--lscolors` | Read file colors from **LS_COLORS** (or the FreeBSD-style **LSCOLORS**). Consult the [Colors section](https://github.com/leo-arch/clifm/wiki/Customization#color-support) for more information. |
| | `--max-dirhist` | Maximum number of visited directories to remember. |
| | `--max-files=NUM` | List only up to `NUM` files. |
| | `--mime-type FILE...` | (Since 1.28.5) Print the MIME type of the specified files and exit. For information on how MIME types are detected, consult the [MIME types](https://github.com/leo-arch/clifm/wiki/Specifics#a-note-about-mime-types) section. |
| | `--mimelist-file=FILE` | Set `FILE` as [Lira's](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener) configuration file. |
| | `--mnt-udisks2` | Use `udisks2` instead of `udevil` (default) for the [`media` command](https://github.com/leo-arch/clifm/wiki/Introduction#media). |
| | `--mounts` | (Since 1.28.13) Prepend indicator (`+`) to directories that are mountpoints. Tip: the `p/pp` command identifies mounted device for these directories in the form **DIR/ -> DEVNAME [FSTYPE]**. The color used for this indicator is defined by the **dm** [color code](https://github.com/leo-arch/clifm/wiki/Customization#colors). N.B.: Linux bind mounts are not supported. |
| | `--names-last` | (Since 1.28.14) Print filenames after metadata instead of before (long view). |
| | `--no-bold` | Disable bold colors. |
| | `--no-cd-auto` | By default, **clifm** changes directories by just specifying the corresponding [ELN](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns) or filename (e.g. `12` instead of `cd 12`). This option forces the use of `cd`. |
| | `--no-classify` | Do not append file type indicators.<sup>2</sup> |
| | `--no-clear-screen` | Do not clear the screen before listing files. |
| | `--no-dereference` | Do not follow symbolic links when listing files. This option overrides `--colorize-symlinks-as-target`. |
| | `--no-file-cap` | Do not check for file capabilities when listing files. |
| | `--no-file-ext` | Do not check files extensions when listing files. |
| | `--no-file-counter` | Disable the [file counter](https://github.com/leo-arch/clifm/wiki/Introduction#interface) for directories. This option is especially useful to speed up the listing process: counting files in directories is expensive. |
| | `--no-fzfpreview` | Disable [file previews for tab completion](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun) (fzf mode only). |
| | `--no-highlight` | Disable [syntax highlighting](https://github.com/leo-arch/clifm/wiki/Specifics#syntax-highlighting). |
| | `--no-history` | Do not write commands to the history file. |
| | `--no-open-auto` | Same as `no-cd-auto`, but for regular files. |
| | `--no-refresh-on-resize` | Do not attempt to [refresh the file list upon window's resize](https://github.com/leo-arch/clifm/wiki/Specifics#a-note-on-tiling-window-managers-and-terminal-multiplexers). |
| | `--no-restore-last-path` | By default, **clifm** saves the last visited directory to be restored in the next session. Use this option to disable this feature. |
| | `--no-suggestions` | Disable the [autosuggestions system](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions). |
| | `--no-tips` | Disable startup tips. |
| | `--no-truncate-names` | Do not truncate filenames longer than `MaxFilenameLen` (see the configuration file). |
| | `--no-unicode` | Do not use Unicode decorations. |
| | `--no-warning-prompt` | Disable the [warning prompt](https://github.com/leo-arch/clifm/wiki/Customization#the-warning-prompt) (used to highlight invalid command names). |
| | `--no-welcome-message` | Disable the welcome message. |
| | `--only-dirs` | List only directories and symbolic links to directories. |
| | `--open=FILE` | Run as a standalone [file opener](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener): open FILE and exit, where FILE can be a regular file or a directory, using either standard notation (`/dir/file`), the URI file scheme (`file:///dir/file`), or an URL (`www.domain` or `https://domain`). |
| | `--opener=APPLICATION` | File opener to use instead of [Lira](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener), **clifm**'s built-in opener. |
| | `--pager-view=MODE` | How to list files in the pager. Possible values: `auto` (default), `long`, and `short`. |
| | `--physical-size` | Display physical file sizes (disk usage) instead of logical sizes (apparent size). |
| | `--preview=FILE` | Run as a standalone file previewer: display a preview of FILE (via [shotgun](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun)) and exit. It can be used with `--shotgun-file` to set a custom configuration file for shotgun. |
| | `--print-sel` | Always print the list of selected files after the current list of files. Since this list could be quite extensive, set a limit to it via the `MaxPrintSelfiles` option in the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file). Defaults to `0` (never take more than half terminal height). Use `-1` to remove the limit, or any positive value. |
| | `--prop-fields=FORMAT` | Set a custom format string for the long view. Consult the [File details](https://github.com/leo-arch/clifm/wiki/Common-Operations#longdetail-view-mode) section for information on how to construct this format string. |
| | `--ptime-style=STYLE` | Date/time style used by the `p/pp` command. See the [`p` command](https://github.com/leo-arch/clifm/wiki/Introduction#p-prop) for information about available styles. |
| | `--readonly` | Run in [read-only mode](https://github.com/leo-arch/clifm/wiki/Specifics#read-only-mode). |
| | `--report-cwd`  | (Since 1.23.11) Report the current directory to the underlying terminal (via the OSC-7 escape sequence, not supported by all terminals). |
| | `--rl-vi-mode` | Set readline to `vi` editing mode (defaults to `emacs` editing mode). |
| | `--secure-cmds` | Sanitize commands sent to the OS to minimize the danger of command injection when running in untrusted environments. Consult the [secure commands section](https://github.com/leo-arch/clifm/wiki/Specifics#b-secure-commands). |
| | `--secure-env` | Run **clifm** in a secure environment (regular mode). Consult the [secure environment section](https://github.com/leo-arch/clifm/wiki/Specifics#a-secure-environment). |
| | `--secure-env-full` | Run **clifm** in a secure environment (paranoid mode). Consult the [secure environment section](https://github.com/leo-arch/clifm/wiki/Specifics#a-secure-environment). |
| | `--sel-file=FILE` | Set FILE as custom [selections file](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection). |
| | `--share-selbox` | Make the [Selection Box](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) common to different profiles. |
| | `--shotgun-file=FILE` | Set FILE as [shotgun's](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun) configuration file. |
| | `--si` | Display file sizes in powers of 1000 (SI units) instead of 1024. | 
| | `--sort-reverse` | Sort in reverse order, for example, z-a instead of a-z. |
| | `--stat FILE...` | Display information for files and exit. |
| | `--stat-full FILE...` | Short for `--stat --dereference --total-size`. |
| | `--time-style=STYLE` | Date/time style used in long view. See [Time styles](https://github.com/leo-arch/clifm/wiki/Common-Operations#time-styles) for more information. |
| | `--tabmode=MODE` | (Since 1.26.1) Set [tab completion](https://github.com/leo-arch/clifm/wiki/Specifics#tab-completion) mode. Supported values: `fzf`, `fnf`, `smenu`, `standard`. Deprecated flags: `--fzftab`, `--fnftab`, `--smenutab`, and `--stdtab`. |
| | `--trash-as-rm` | Make the `r` command [trash files](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files) instead of removing them. |
| | `--unicode` | By default, Unicode decorations are used if Unicode support is detected. Use this option to force Unicode decorations even if no support is detected. |
| | `--virtual-dir=DIR` | Use `DIR` as **clifm**'s [virtual directory](https://github.com/leo-arch/clifm/wiki/Advanced#virtual-directories). |
| | `--virtual-dir-full-paths` | Print filenames in [virtual directories](https://github.com/leo-arch/clifm/wiki/Advanced#virtual-directories) as absolute paths instead of just basenames. |
| | `--vt100` | Run in [VT100-compatible mode](https://github.com/leo-arch/clifm/wiki/Extra#clifm-running-on-a-dec-vt100-terminal-1978). |


<sup>1</sup> Before version 1.28.6, `-L` had the opposite function: do not follow symbolic links. It was changed to keep consistency with other tools. For the same reason, `--no-dereference` was added. 

<sup>2</sup> When colors are disabled, the following file type indicators (if `classify` is enabled, which is the default) are used:

| Indicator | File type |
| --- | --- |
| `/` | Directory |
| `@` | Symbolic link |
| `!` | Broken symbolic link |
| `*` | Executable file |
| `=` | Socket |
| `+` | Block device |
| `-` | Character device |
| `\|` | FIFO/pipe |
| `?` | Unknown |

---

## Command-line expansions

In addition to the standard shell expansions, such as variables,<sup>1</sup> [aliases](https://github.com/leo-arch/clifm/wiki/Customization#aliases), wildcards, braces, tilde, and command substitution, **clifm** offers a unique set of expansions, including:

| Identifier | Brief description | Example | Full information |
| --- |  --- | --- | --- |
| ELNs | A number representing the Entry List Number of a listed file is expanded to its corresponding filename. You can type `ELN<TAB>` to convert the ELN into the filename. ELN ranges are also supported. | `t 1-3` will move the files with ELNs 1 through 3 to the trash. | [Entry List Numbers](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns) |
| `s:` | This prefix expands to all selected files (as absolute paths). To get the list of selected files type `s:<TAB>`. The `sel`  keyword can be used as well, but, unlike `s:`, it can only be used after the first word, i.e., as a command parameter. | `m sel` (or `m  s:`) will move all selected files to the current directory. | [File selection](https://github.com/leo-arch/clifm/wiki/Common-Operations#2-operating-on-selected-files) |
| `b:` | This prefix expands to all bookmarked files (as absolute paths). Enter `b:` followed by a bookmark name to expand to the absolute path referred to by that bookmark. To get the list of available bookmarks, type `b:<TAB>`. | `p b:work` will print the file properties of the bookmark named `work`. | [Bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#operating-on-specific-bookmarks) |
| `t:` | This prefix is used to access tagged files. Type `t:<TAB>` to get the list of available tags. Type `t:TAG<TAB>` to get the list of files tagged as TAG. `t:TAG` expands to all files tagged as TAG (as absolute paths). | `s t:old` will select all files tagged as `old`. | [File tags](https://github.com/leo-arch/clifm/wiki/Common-Operations#4-operating-on-tagged-files) |
| `w:` | This prefix expands to a specific workspace (as absolute path) | `c sel w:3` will copy all selected files to the third workspace. | [Workspaces](https://github.com/leo-arch/clifm/wiki/Specifics#the-w-construct) |
| `=` | This prefix is used to filter files according to their type. Type `=<TAB>` to get the list of available file types in the current directory. Also, type `=x<TAB>` to get the list of executable files in the current directory. | `r =D =F =L` will remove all empty directories, empty regular files, and broken symbolic links in the current directory. | [File filters](https://github.com/leo-arch/clifm/wiki/Advanced#5-filter-expressions) (includes the list of [available file type characters](https://github.com/leo-arch/clifm/wiki/Advanced#available-file-type-characters)) |
| `@` | This prefix is used to filter files according to their MIME type. Type `@<TAB>` to  get the list of MIME types available in the current directory. | `br @image` will bulk rename all files in the current directory whose MIME type includes the word `image`. | [File filters](https://github.com/leo-arch/clifm/wiki/Advanced#5-filter-expressions) |
| `,` | A single comma expands to the pinned directory. | `c =o ,` will copy all other-writable files in the current directory to the pinned directory. | [Pin a directory](https://github.com/leo-arch/clifm/wiki/Introduction#pin) | 
| `re:` | A regular expression following `re:` (the regular-expression introducer) expands to all matching filenames | `br re:^doc.*` will bulk rename all filenames starting with `doc`. | [Wildcards and regex](https://github.com/leo-arch/clifm/wiki/Advanced#wildcards-and-regex) |
| `gl:` | A glob expression following `gl:` (the glob-expression introducer) expands to all matching filenames | `br gl:doc*` will bulk rename all filenames starting with `doc`. | [Wildcards and regex](https://github.com/leo-arch/clifm/wiki/Advanced#wildcards-and-regex) |
| Fastback | Quickly change to any parent directory using a series of dots. | `...` or `......`. | [Fastback](https://github.com/leo-arch/clifm/wiki/Introduction#fastback) |
| `mnt:` | (Since 1.28.8) Expands to the directory used to mount archives (ZIP, ISO, etc) | `cd mnt:` | [Archiving](https://github.com/leo-arch/clifm/wiki/Advanced#archives) |

> [!TIP]
> Needless to say, combinations are possible. For example, the command `c sel b:work @image =L 1-3 ,` will copy all selected files, the bookmark named `work`, all images, broken symbolic links in the current directory, and files with ELNs 1 through 3 to the pinned directory.

> [!NOTE]
> Alongside these expansions, **clifm** also supports [tab completion](https://github.com/leo-arch/clifm/wiki/Specifics#expansions-completions-and-suggestions) (including deep fzf integration, [file previews](https://github.com/leo-arch/clifm/wiki/Advanced#files-preview), and [image previews](https://github.com/leo-arch/clifm/tree/master/misc/tools/imgprev)), [keyboard shortcuts](https://github.com/leo-arch/clifm/wiki/Introduction#keybindings), [syntax highlighting](https://github.com/leo-arch/clifm/wiki/Specifics#syntax-highlighting), [autosuggestions](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions), history, [file-management specific commands](#commands-short-summary), [workspaces](https://github.com/leo-arch/clifm/wiki/Specifics#workspaces), [directory jumper](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroos-frecency-algorithm), [plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins), and highly customizable and modern [command prompts](https://github.com/leo-arch/clifm/wiki/Customization#the-prompt), to name just a few, to further improve the command-line workflow.<sup>2</sup>

<sup>1</sup> While environment variables are supported by default, the use of user-defined variables needs to be enabled first using the `--int-var` command-line switch.

<sup>2</sup> For a more comprehensive list of features, please refer to the [Features section](https://github.com/leo-arch/clifm?tab=readme-ov-file#heavy_check_mark-features).

---

## Commands: Short summary

For more information about each of these commands click on the link provided by the `Full description` column. You could also take a look at these few [basic usage examples](https://github.com/leo-arch/clifm/wiki/Common-Operations#basic-usage-examples).

Help for all internal commands can be accessed via the `-h` or `--help` options.

**NOTE**: Tab completion and [auto-suggestions](https://github.com/leo-arch/clifm/wiki/Specifics#auto-suggestions) are available for long commands.

**NOTE 2**: Arguments enclosed in square brackets (`[]`) are optional.

**NOTE 3**: When running commands via `sudo` (or `doas`) no **clifm** (internal) command will work, for the simple reason that `sudo` (or `doas`) doesn't know anything about these commands: they only know about commands in `PATH`. However, you can always run **clifm** as root (e.g. `sudo clifm`) or run a new instance of the program via the [`X` command](https://github.com/leo-arch/clifm/wiki/Introduction/#x-x-dir) (note the uppercase).

| Short format | Long format | Options | Short description | Example | Full description |
| --- | --- | --- | --- | --- | --- |
| `...` | | | Change to any parent directory | `... > ~/Dowloads` | [Here](#fastback) |
| | | _FILE/DIR_ | Open _FILE_ or change to _DIR_. Auto-open (`ao`) and autocd (`acd`) must be set to on (default) | `/media` or `12` (provided `12` is a valid [ELN](https://github.com/leo-arch/clifm/wiki/Common-Operations#elns)) | [Here](#filedir) |
| `/` | | _PATTERN [-filetype] [-r] [DIR]_ | Search for files | `/*.png` | [Here](#pattern) |
| `;`, `:` | | _[CMD]_ | Run _CMD_ via the system shell. If no _CMD_, just spawn a new system shell | `;chmod 644 file` | [Here](#cmd-cmd) |
| `ac`, `ad` | | _FILE..._ | Archive/compress (`ac`) or dearchive/decompress (`ad`) files | `ac sel` (archive/compress selected files - <kbd>Ctrl+Alt+a</kbd>) or `ad myfile.tar.gz` (decompress/dearchive this file)  | [Here](#ac-ad) |
| `acd` | `autocd` | _[on, off, status]_ | Toggle autocd on/off | `acd off` | [Here](#acd-autocd) |
| | `actions` | _[list] [edit [APP]]_ | List actions or edit the actions file | `actions edit` | [Here](#actions) |
| | `alias` | _[import FILE] [list] [NAME]_ | Print, list, or import aliases from FILE | `alias import ~/.bashrc` | [Here](#alias) |
| `ao` | `auto-open` | _[on, off, status]_ | Toggle auto-open on/off | `ao off` | [Here](#ao-auto-open) |
| | `auto` | _[list] [unset] [OPTION=VALUE],..._ | Set a temporary autocommand for the current directory | `auto lv=1,cs=nord` | [Here](#auto) |
| `b` | `back` | _[h, hist] [clear] [!ELN]_ | Go back to the previously visited directory | `b` - <kbd>Shift+Left</kbd> or <kbd>Alt+j</kbd> | [Here](#b-back) |
| `bb` | `bleach` | _FILE..._ | Rename filenames using only ASCII characters | `bb Downloads/*` | [Here](#bb-bleach) |
| `bd` | | _NAME_ | Change to parent directory matching _NAME_ | `bd git` | [Here](#bd) |
| `bl` | | _ELN/FILE..._ | Create symbolic links (in the current directory) for each specified file | `bl file file2 dir/ 23` | [Here](#bl) |
| `bm` | `bookmarks` | _[a, add PATH] [d, del] [edit] [NAME]_ | Manage bookmarks | `bm mybookmark` - <kbd>Alt+b</kbd> | [Here](#bm-bookmarks) |
| `br` | `bulk` | _FILE... [:EDITOR]_ | Bulk rename files | `br sel` | [Here](#br-bulk) |
|  `c`, `m`, `r`, `md` | | | Copy, move/rename, delete files, and create directories respectively | `m 34 2` (move the file whose ELN is `34` to the directory whose ELN is `2`) | [Here](#c-m-md-r) |
| | `colors` | | Print the list of currently used color codes | `colors` | [Here](#colors) |
| `cd` | | _[DIR]_ | Change directory to _ELN/DIR_ | `cd 2` or `cd mydir` | [Here](#cd) |
| `cl` | `columns` | _[on, off]_ | Toggle columned file listing | `cl off` | [Here](#cl-columns) |
| `cmd` | `commands` | | Jump to the COMMANDS section in the manpage | `cmd` | [Here](#cmd-commands) |
| | `config` | _[edit [APP]] [dump] [reset] [reload]_ | Open/edit the main configuration file | `config edit` - <kbd>F10</kbd> | [Here](#config) |
| `cs` | `colorschemes` | _[edit [APP]] [name] [preview] [check-ext] [COLORSCHEME]_ | List, set or edit color schemes | `cs nord` (change color scheme to `nord`) | [Here](#cs-colorschemes) |
| `d` | `dup` | _FILE..._ | Duplicate files | `d file1 file2` | [Here](#d-dup) |
| `dh` | | _[STRING] [PATH] [!ELN]_ | Access the directory history list | `dh <TAB>` | [Here](#dh) |
| `ds` | `desel` | _[*, a, all] [FILE...]_ | Deselect one or more selected files | `ds *` - <kbd>Alt+d</kbd> | [Here](#ds-desel) |
| `exp` | | _[FILE...]_ | Export _FILE(s)_ to a temporary file | `exp sel` - <kbd>Ctrl+Alt+e</kbd> | [Here](#exp) |
| `ext` | | _[on, off, status]_ | Toggle external commands on/off | `ext off` | [Here](#ext) |
| `f` |  `forth`  | _[h, hist] [clear] [!ELN]_ | Move forward in the directory history list | `f` - <kbd>Shift+Right</kbd> or <kbd>Alt+k</kbd> | [Here](#f-forth) |
| `fc` | | _[on, off, status]_ | Toggle the file counter on/off | `fc off` - <kbd>Alt+g</kbd> | [Here](#fc) |
| `ft` | `filter` | _[unset] [[!]REGEX,=FILE-TYPE-CHAR]_ | Filter the current list of files | `ft .*\.` (list _only_ hidden files) or `ft !.*\.` (_exclude_ hidden files) | [Here](#ft-filter) |
| `fz` | | _[on, off]_ | Toggle recursive directory sizes on/off (only for long view mode) | `fz on` | [Here](#fz) |
| `gd` |  `group-dirs` | _[first, last, false]_ | Specify how to group directories | `gd last` - <kbd>Alt+g</kbd> | [Here](#gd-group-dirs) |
| `hf, hh` |  `hidden` | _[on, off, first, last, status]_ | Toggle hidden files on/off | `hh` - <kbd>Alt+.</kbd> | [Here](#hf-hh-hidden) |
| | `history` | _[edit] [clear] [-n] [on, off, status, show-time]_ | List, edit or clear the commands history list | `history -10 show-time` (list last 10 entries, with timestamps) | [Here](#history) |
| | `icons` | _[on, off]_ | Toggle icons | | [Here](#icons) |
| `j`, `jc`, `jl`, `jp`, `je` | | | Directory jumper | `j ho sr` (jump to a directory in the jump database matching `ho` and `sr`) | [Here](#j-jc-jl-jp-je) |
| `k` | | | Toggle follow-links (long view only) | | [Here](#k) |
| `kk` | | | Toggle max-filename-len | | [Here](#kk) |
| `kb` | `keybinds` | _[list] [edit [APP]] [conflict] [reset] [readline]_ | Handle keybindings | `kb edit` -  <kbd>F9</kbd> | [Here](#kb-keybinds) |
| `l`, `le` | | | Create/edit symbolic links | `l target_file link_name`  | [Here](#l-le) |
| `ll`, `lv` | | | Toggle [long/detail view mode](https://github.com/leo-arch/clifm/wiki/Common-Operations#longdetail-view-mode) | `ll` - <kbd>Alt+l</kbd> | [Here](#ll-lv) |
| `lm` | | _[on, off]_ | Toggle the [light mode](https://github.com/leo-arch/clifm/wiki/Specifics#speed-and-performance) on/off | `lm on` - <kbd>Alt+y</kbd> | [Here](#lm) |
| | `log` | _[cmd, msg [list, on, off, status, clear]]_ | Enable, disable, clear, list or check status of program logs | `log` | [Here](#log) |
| | `media` | | Handle storage devices | `media` | [Here](#media) | 
| `mf` | | _[NUM, unset]_ | List only up to _NUM_ files (`unset` removes the limit) | `mf 20` | [Here](#mf) |
| `mm` | `mime` | _[open FILE] [info FILE] [edit] [import]_ | Manage default opening applications | `mm info 12`, `mm edit` - <kbd>F6</kbd> | [Here](#mm-mime) |
| `mp` | `mountpoints` | | List available mountpoints and change the current working directory to the selected mountpoint | `mp` - <kbd>Alt+m</kbd> | [Here](#mp-mountpoints) |
| `msg` | `messages` | _[clear]_ | List or clear program messages | `msg clear` - <kbd>Alt+t</kbd> | [Here](#msg-messages) |
| `n` | `new` | _[FILE DIR/]_ | Create new files and/or directories | `n file` or `n dir/` - <kbd>Alt+n</kbd> | [Here](#n-new) |
| | `net` | _[NAME] [list] [edit [APP]] [m, mount NAME] [u, unmount NAME]_ | Manage remote filesystems | `net mount smb_work` | [Here](#net) |
| `o` | `open` | _FILE [APPLICATION]_ | Open _FILE_ | `o5` | [Here](#o-open) |
| `oc` | | _FILE..._ | Interactively change files ownership | `oc file.txt` | [Here](#oc) |
| | `opener` | _[default] [APPLICATION]_ | Set opener to _APPLICATION_ (or `Lira` if set to `default`) | `opener xdg-open` | [Here](#opener) |
| `ow` | | _FILE [APPLICATION]_ | Open _FILE_ with selected application | `ow 5` | [Here](#ow)
| `p` | `prop` | _FILE..._ | Print file properties for _FILE_ | `p34` or `p34-36 40` | [Here](#p-prop) |
| | `path`, `cwd` | | Print the current working directory. | `cwd` | [Here](#path-cwd) |
| `pc` | | _FILE..._ | Interactively change files permissions | `pc file.txt` | [Here](#pc) |
| `pf` | `profile` | _[list] [set, add, del PROFILE] [rename PROFILE NEW_NAME]_ | Handle profiles | `pf set myprofile` - <kbd>Ctrl+Alt+[o/p]</kbd> | [Here](#pf-profile) |
| `pg` | `pager` | _[on, off, status, NUM]_ | Handle _[Mas](https://github.com/leo-arch/clifm/wiki/Introduction#pg-pager)_, the built-in pager | `pg` | [Here](#pg-pager) |
| | `pin` | _[FILE/DIR]_ | Pin a file or directory | `pin DIR` | [Here](#pin) |
| | `prompt` | _[set NAME, list, edit, reload, unset]_ | Temporarily change the current prompt | `prompt coolprompt` | [Here](#prompt) |
| `q`, `Q`, | `quit`, `exit` | | Gracefully quit **clifm**. Use `Q` to enable the [CD on quit](https://github.com/leo-arch/clifm/wiki/Advanced#cd-on-quit) functionality | `q` - <kbd>F12</kbd> | [Here](#q-quit-exit-q) |
| `rf` | `refresh` | | Refresh the screen, that is, reprint files in the current directory and update the prompt. If the `autocd` function is enabled, `rf` is equivalent to `.` | `rf` - <kbd>Ctrl+r</kbd> | [Here](#rf-refresh) |
| `rl` | `reload` | | Reload all settings, except those passed as command-line arguments, from the configuration file | `rl` | [Here](#rl-reload) |
| `rr` | | _[DIR] [:EDITOR]_ | Bulk remove files via a text editor | `rr mydir :vi` | [Here](#rr) | 
| `s` | `sel` | _FILE... [-i/--invert] [[!]PATTERN] [-filetype] [:PATH]_ | Select files | `s *.png` | [Here](#s-sel) |
| `sb` | `selbox` | | Show the elements currently contained in the Selection Box | `sb` - <kbd>Alt+s</kbd> | [Here](#sb-selbox) |
| `st` | `sort` | _[METHOD] [rev]_ | Set sort method to _METHOD_ | `st size` - <kbd>Alt+[x/z]</kbd> | [Here](#st-sort) |
| | `stats` | | Print statistics for files in the current directory | `stats` | [Here](#stats) |
| `t` | `trash` | _[FILE...] [list] [clear, empty] [del [FILE(s)]]_ | Move files to the trash can | `t34` | [Here](#t-trash) |
| | `tag` | _[add, del, list, list-full, merge, new, purge, rename, untag] [FILE]... [[:]TAG]_ | Main command of the files tagging system | `tag add file1 file2 :images` | [Here](#tag) |
| `te` | | _FILE..._ | Toggle executable bit on _FILE(s)_ | `te45` | [Here](#te) |
| | `tips` | |  Print the list of **clifm** tips | `tips` | [Here](#tips) |
| `u` | `untrash` | _[*, a, all] [FILE(s)]_ | Restore (untrash) trashed files to their original location | `u *` - <kbd>Alt+u</kbd> | [Here](#u-untrash) |
| | `unpin` | | Unpin pinned directory | `unpin` | [Here](#unpin) |
| `vv` | | _FILE... DIR_ | Copy _FILE(s)_ to _DIR_ and bulk rename them at once | `vv sel mydir` | [Here](#vv) |
| `ver` | `version` | | Show **clifm** version details | `ver` | [Here](#ver-version) |
| | `view` | _[FILE... \| edit [APP] \| purge]_ | Preview files in full-screen mode | `view` | [Here](#view) |
| `ws` | | _[NUM/NAME, +, -]_ | Switch workspaces | `ws3` - <kbd>Alt+n</kbd>, where `n` is the workspace number | [Here](#ws) |
| `x`, `X` | | _[DIR]_ | Open _DIR_, or the current directory if _DIR_ is not specified, in a new instance of **clifm** (as root if `X`, as unprivileged user if `x`) | `x` - <kbd>Ctrl+Alt+x</kbd> | [Here](#x-x) |

**Z-commands** are built-in command aliases that provide easier and more consistent names for file-listing functions. This is the list of available aliases (you can also press <kbd>z<TAB></kbd> to generate this same list):

| Alias | Aliases command | Description |
| --- | --- | --- |
| `zc` | `fc` | Toggle file-counter |
| `zd` | `ff` | Toggle list-directories-first |
| `zf` | `k` | Toggle follow-symlinks |
| `zh` | `hf` | Toggle hidden-files |
| `zi` | `icons` | Toggle icons |
| `zn` | `kk` | Toggle max-filename-len |
| `zo` | `od` | Toggle list-directories-only |
| `zp` | `view` | Preview files in full-screen |
| `zr` | `fz` | Toggle recursive-directory-size |
| `zs` | `ci` | Toggle case-sensitive-sort |
| `zv` | `sr` | Toggle sort-reverse |
| `zx` | `ll` | Toggle long-view |
| `zy` | `lm` | Toggle light-mode |
| `zz` | `quit` | Exit |

**NOTE**: Some shell builtin commands have been implemented to make them work in **clifm**: `pwd`, `export`, `unset`, and `umask`. For more information use the `--help` option with any of these commands.

## Commands: Detailed description

### Preliminary notes:

#### ELN
`ELN` stands for `Entry List Number`. For example: in the line `12 openbox` (when listing files), `12` is the ELN corresponding to the file named `openbox`. The slash followed by a number (`/xx`) after directories and symbolic links to directories (the file counter) indicates the number of files contained by the corresponding directory, excluding self and parent directories (`.` and `..` respectively).

#### ELN-filename conflict
In case of ELN-filename conflict the backslash can be used to prevent ELN expansion. For example, if we have at least two files, and one of them in named `2`, then **clifm** cannot know in advance if the command refers to the ELN `2` or to the file named `2`. In we want the ELN, we just write the ELN number, for example: `s2`. But if we want the filename, we need to escape the filename using the backlash character: `s \2`.

#### Fused parameters
**Clifm** supports fused parameters for internal commands taking an ELN or range of ELNs as parameters. Much like short options for command-line programs, you can drop or omit the space between internal commands and the corresponding ELN passed as argument. In general, you can write `CMDELN` instead of `CMD ELN`. For example: `o12` or `s1-5` instead of `o 12` and `s 1-5` respectively. Bear in mind, however, that when omitting the space character, tab completion and auto-suggestions for ELNs will not be available. If there is a file named `o12` (more generally, CMDELN), and you want to refer to this file instead of a **clifm** command, escape the filename to prevent the split; for example: `\o12`.

#### Commands history

Just like most shells out there, **clifm** keeps a record, not only of [visited directories](https://github.com/leo-arch/clifm/wiki/Introduction#b-back), but also of entered commands. Use the <kbd>Up</kbd> and <kbd>Down</kbd> keys to move backwards and forwards through this list. However, not everything is recorded: there is no need to fullfil this list with useless commands. This is the list of excluded entries:

1) Commands starting with space: usefull when you want to explictly avoid recording your command
2) A few fixed commands: `rf`, `history`, and `.`
3) Single ELNs such as `9`, `74` or `75`
4) History expansion commands (!)
5) Consequtively equal commands

---
## List of commands

* [...](#fastback)
* [FILE/DIR](#filedir)
* [/PATTERN](#pattern)
* [;CMD](#cmd-cmd)
* [ac, ad](#ac-ad)
* [acd, autocd](#acd-autocd)
* [actions](#actions)
* [alias](#alias)
* [ao auto-open](#ao-auto-open)
* [auto](#auto)
* [b, back](#b-back)
* [bb, bleach](#bb-bleach)
* [bd](#bd-name)
* [bm, bookmarks](#bm-bookmarks)
* [br, bulk](#br-bulk)
* [c, m, md, r](#c-m-md-r)
* [colors](#colors)
* [cd](#cd)
* [cl, columns](#cl-columns)
* [cmd, commands](#cmd-commands)
* [config](#config)
* [cs, colorschemes](#cs-colorschemes)
* [d, dup](#d-dup)
* [dh](#dh)
* [ds, desel](#ds-desel)
* [exp](#exp)
* [ext](#ext)
* [f, forth](#f-forth)
* [fc](#fc)
* [fs](#fs)
* [ft, filter](#ft-filter)
* [fz](#fz)
* [gd, group-dirs](#gd-group-dirs)
* [hf, hh, hidden](#hf-hh-hidden)
* [history](#history)
* [icons](#icons)
* [j (jump)](#j-jc-jl-jp-je)
* [k](#k)
* [kk](#kk)
* [kb, keybinds](#kb-keybinds)
* [l, le](#l-le)
* [ll, lv](#ll-lv)
* [lm](#lm)
* [log](#log)
* [media](#media)
* [mf](#mf)
* [mm, mime](#mm-mime)
* [mp, mountpoints](#mp-mountpoints)
* [msg, messages](#msg-messages)
* [n, new](#n-new)
* [net](#net)
* [o, open](#o-open)
* [oc](#oc)
* [opener](#opener)
* [ow](#ow)
* [p, prop](#p-prop)
* [pc](#pc)
* [pf, profile](#pf-profile) 
* [pg, pager](#pg-pager)
* [pin](#pin)
* [prompt](#prompt)
* [q, quit, exit, Q](#q-quit-exit-q)
* [rf](#rf-refresh)
* [rl](#rl-reload)
* [rr](#rr)
* [s, sel](#s-sel)
* [sb, selbox](#sb-selbox)
* [st, sort](#st)
* [stats](#stats)
* [t, trash](#t-trash)
* [tag](#tag)
* [te](#te)
* [tips](#tips)
* [u, untrash](#u-untrash)
* [unpin](#unpin)
* [vv](#vv)
* [ver](#ver-version)
* [view](#view)
* [ws](#ws)
* [x, X](#x-x)

---

#### Fastback

**Clifm** implements a fastback function, that is to say, the conversion of `... n` or `cmd ... n` into `../.. n` or `cmd ../.. n`. In other words, subsequent dots after `..` will be converted each into `/..`. For example, if you are in your home directory and type `...` or `cd ...`, and since `...` amounts to `../..`, you will be taken to the root directory. Tab completion and suggestions are available for this function.

<p align="left"><img src="https://i.postimg.cc/1RNqXZwf/fastback.png"></p>

A similar function is provided by the [backdir function](#bd).

#### _FILE/DIR_

If the **autocd** and **auto-open** functions are enabled, which is the default, open _FILE_ or change directory to _DIR_. In other words, `FILE` amounts to `open FILE` or `o FILE`, and `DIR` to `cd DIR`. ELNs, of course, are allowed. Example: `12`. See the [open](https://github.com/leo-arch/clifm/wiki/Introduction#o-open) and [cd](https://github.com/leo-arch/clifm/wiki/Introduction#cd) commands respectively. If the file is not a directory, it will be opened with the default associated application (see the [`mime` command](https://github.com/leo-arch/clifm/wiki/Introduction#mm-mime)). To open the file with a different application, use the [`ow` command](#ow-elnfilename-application) or append the desired application to the end of the input string. E.g.: `file app`. Of course, `app file` also works.

---

#### /_PATTERN_

Arguments: **[-filetype] [-r] [DIR]**

This is the quick search function. Type `/` followed by a pattern, to list all filenames matching that pattern in the current directory (or in _DIR_ if specified). For example, the command

```sh
/*.pdf
```
lists all PDF files in the current directory, while

```sh
/*.pdf ~/Downloads
```
lists all PDF file in the `~/Downloads` directory.

> [!TIP]
> By default, the pattern is resolved using the pattern matching method specified by the `SearchStrategy` option in the configuration file (defaults to `glob`). To force the use of a specific method for the current search, use the `gl:` (for glob) or `re:` (for regex) prefixes. For example, the command
> ```sh
> /re:.*.pdf$
> ```
> forces the use of regex for the current search.\
> Note that these prefixes are available since version 1.28.16.

> [!TIP]
> If no further parameter is provided, but only a glob pattern (wildcards), you can expand the pattern into the corresponding           matches by hitting the <kbd>Tab</kbd> key. For example, to list all C files in the current directory: `/*.c<TAB>`.

> [!TIP]
> You can list previously used search patterns using the <kbd>Tab</kbd> key: `/*<TAB>`.

> [!NOTE]
> Expressions containing no pattern metacharacter are automatically transformed into a glob/regular expression  (depending  on the pattern matching method currently used). For example, `/test` becomes `*test*` (if using glob), or `/.*test.*` (if using regex).

**1. Starting directory**

To search for files in any directory other than the current directory, specify the directory name as a further parameter (DIR). For example, the command
```sh
/A* /media
```
searches for all files starting with `A` in the directory `/media`.

**2. File type filter**

The result of the search could be further filtered by specifying a filter type: 

| Filter | Target |
| --- | --- |
`-b` | Block device |
`-c` | Character device |
`-d` | Directory |
`-f` | Regular file |
`-l` | Symbolic link |
`-p` | FIFO/pipe |
`-s` | Socket |
`-O` | Door (Solaris) |
`-P` | Port (Solaris) |

For example, 

```sh
/[.-].*d$ -d Documents/
```
will list all **directories** containing a dot or a dash and ending with `d` in the directory named `Documents`.

**3. Invert matching**

Prepend  the  pattern with an exclamation mark (`!`) to invert its meaning. For example, the command

```sh
/!*s -d /etc
```
will match all directories in `/etc` **not** ending with `s`, just as `/!D*` will match all files in the current directory **not** starting with `D`.

**4. Recursive search**

To perform a recursive search, use the `-r` parameter, and, optionally, a starting path (DIR) (note that file type filters are not allowed in this mode). For example, the command

```sh
/*.conf -r /etc
```
recusively lists all files ending with `.conf` starting in the directory `/etc`. 

The search is performed using **find**(1) as follows: `find STARTING_DIR MODE PATTERN`, where MODE is one of:

**-name**: if using `glob` and `IgnoreCase` is set to false\
**-iname**: if using `glob` and `IgnoreCase` is set to true\
**-regex**: if using `regex` and `IgnoreCase` is set to false\
**-iregex**: if using `regex` and `IgnoreCase` is set to true

---

#### **;**_[CMD]_, **:**_[CMD]_

If no _CMD_, but just `;` or `:`, run the default shell in the current working directory. If _CMD_ is specified, skip all **clifm** expansions and run the input string (_CMD_) as is via the default system shell. For example, `;ls 2` will not expand `2` to the filename whose ELN is `2`, but will pass the entire string to the system shell, say Bash, as follows: `sh -c 'ls 2'`.

---

#### **ac, ad**

Arguments: **ELN/FILE ... n**

Archive/compress and dearchive/decompress one or multiple files and/or directories. The archiver function brings two modes: `ac`, to generate archives or compressed files, and `ad`, to decompress or dearchive files, either just listing, extracting, recompressing, or mounting their content. In this latter case, the mountpoint used automatically is `$HOME/.config/clifm/PROFILE/mounts/ARCHIVE_NAME`.

The function accepts single and multiple filenames, wildcards, ELN ranges, and the `sel` keyword. For example: `ac sel`, `ac 4-25 myfile`, or `ad *.tar.gz`. Multiple archive/compression formats are supported, including `Zstandard`. When it comes to `ISO 9660` files only single files are supported.

The archive mount function for non ISO files depends on `archivemount`, while the remaining functions depend on `atool` and other third-party utilities for archive formats support, for example, `p7zip`. `p7zip` is also used to manage most decompressing options for `ISO 9660` files, except for `mount`, in which case **mount**(8) is used. Creation of ISO files is done via **genisoimage**(1). For more information consult **atool**(1), **archivemount**(1), **zstd**(1), and **7z**(1).

---

#### **acd, autocd**

Arguments: **[on, off, status]**

Toggle the autocd function on/off. If set to on, `DIR` amounts to `cd DIR`.

---

#### **actions**

Arguments: **[list] [edit [APP]]**

To list available action actions (_aka_ plugins), use the `list` subcommand. Note that, since `list` is the default action, it can be omitted.

Use the `edit` subcommand to add, remove or modify custom actions (using `APP` is specified or the default associated application otherwise).

The aim of this function is to allow the user to easily add custom commands and functions to **clifm**. In other words, the actions function is a plugins capability.

The general procedure is as follows:

**a)** Bind a custom action name to an executable file written in any language you want, be it a shell or a Python script, a C program or whatever you like (using the `actions.clifm` file located in the configuration directory). For example: 

```
myaction=myscript.sh
```

**b)** Now, drop the corresponding script (in our example, `myscript.sh`) into the plugins directory (see the [files](https://github.com/leo-arch/clifm/wiki/Specifics#files) section).

**c)** Once this is done, you can call the script using the custom action name defined before as if it were any other command: run `myaction`, and `myscript.sh` will be executed.

All arguments passed to the action command are passed to the script or program as well (which is run via the system shell).

The [plugins](https://github.com/leo-arch/clifm/wiki/Advanced#plugins) provided with **clifm** could be used as a starting point to create custom plugins.

---

#### **alias**

Arguments: **[import FILE] [list] [NAME]**

Consult the [aliases section](https://github.com/leo-arch/clifm/wiki/Customization#aliases).

<!---
With no argument (or with `list`), it prints the list of available aliases, if any. To get information about a specific alias, type `alias` followed by the corresponding alias name. To write a new alias enter `config` (or press <kbd>F10</kbd>) to open the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file) and add a line like this one: `alias name='command args...'` or `alias name='directory'`.

To import aliases from a file, provided it contains aliases in the specified form, use the `import` option. Aliases conflicting with some of the internal commands will not be imported.

However, a neat usage for the alias function is not so much to bind short keys to commands, but to files and directories visited regularly. In this way, it is possible to bind as many files or directories, no matter how deep they are in the filesystem, to very short strings, even single characters. For example, `alias w='/some/file/deep/in/the/filesystem'`. Now, no matter where we are, we can enter `w`, provided **autocd** and/or **auto-open** function are enabled, to access the file or directory we want. Theoretically at least, this procedure could be repeated until the system memory is exhausted.

To create multiple aliases for files at once, this is the recommended procedure:

1) Select all files you want to alias with the `sel` function: `s file1 file2 file3 ...`. \
2) Export the selected files to a temporary file running `exp sel`; \
3) Edit this file to contain only valid alias lines:

```sh
alias a1='file1'
alias b1='file2'
alias c1='file3'
```

**NOTE**: Make sure alias names do not conflict with other commands, either internal or external. To bypass the conflicts check, performed automatically by the `alias import` command, you can edit the aliases file manually.

4) Finally, import this file with the alias function: `alias import tmp_file`. Now, you can access any of these files by entering just a few characters: a1, b1, and c1.
-->

---

#### **ao, auto-open**

Arguments: **[on, off, status]**

Toggle the auto-open function on/off. If set to on, `FILE` amounts to `open FILE`.

---

#### **auto**

Arguments: **[list | none | unset | OPTION=VALUE,...]**

Set a temporary autocommand for the current directory.

Unlike [permanent autocommands](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands), defined in the configuration file, options set via the `auto` command are **temporary**, i.e., valid only for the current directory and the current session.

Options set via this command take precedence over both permament autocommands and regular options (set either via the command line or the configuration file).

**Examples**

List available autocommands
```
auto list
```

List files in the current directory in long view
```
auto lv=1
```
List only PDF files, set the color scheme to nord, and sort files by size
```
auto ft=.*\.pdf$,cs=nord,st=size
```
The same list of options can be specified sequentially (i.e., previous options are preserved)
```
auto ft=.*\.pdf$
auto cs=nord
auto st=size
```
Unset the files filter and the color scheme, and change sort to blocks
```
auto ft=,cs=,st=blocks
```
Unset all temporary autocommands previously set for the current directory
```
auto unset
```
Reload the current directory ignoring all autocommands (including permanent autocommands)
```
auto none
```
For the list of available option codes consult the [autocommands](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands) section or enter `help autocommands`.

---

#### **b, back**

Arguments: **[h, hist] [clear] [!ELN]**

Unlike `cd ..`, which sends you to the parent directory of the current directory, the `back` command (with no argument) sends you back to the previously visited directory.

**Clifm** keeps a record of all visited directories. You can see this list by typing `b hist`, or `b h`, and you can access any element in this list by passing the corresponding ELN in this list (preceded by an exclamation mark) to the back command. Example:

```sh
:) > ~ $ bh
1 /home/user
2 /etc
3 /proc
:) > ~ $ b !3
:) > /proc $
```

**NOTE**: The highlighted line indicates the current position of the back function in the directory history list.

Finally, you can also clear this history list by typing `b clear`.

If you want to go forth, instead of backwards, in the directory history list, use the [forth command](https://github.com/leo-arch/clifm/wiki/Introduction#f-forth): in short, enter `f` or press <kbd>Shift+Right</kbd> (or <kbd>Alt+k</kbd>).

To prevent directories from being added to the directory history list, use the [DirhistIgnore](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file) option in the main configuration file.

The best way of navigating the directory history list, however, is via the [directory jumper function](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroos-frecency-algorithm) using the [j command](https://github.com/leo-arch/clifm/wiki/Introduction#j-jc-jl-jp-je). Take a look at the [`dh` command](#dh-path-eln) as well.

---

#### **bb, bleach**

Arguments: **ELN/FILE ... n**

_Bleach_ is a builtin filenames sanitizer (based on [detox](https://github.com/dharple/detox)), whose main aim is to rename filenames using only ASCII characters.

_Bleach_ sanitize filenames by either removing extended-ASCII/Unicode characters without an ASCII alternative/similar character, or by translating these characters into an alternative ASCII character based on familiarity/similarity.<sup>1</sup>

These following rules are used to generate new filenames:

* NUL (`\0`) and slash (`/`) characters are completely disallowed
* Only characters from the [Portable Filename Characters Set](https://dwheeler.com/essays/fixing-unix-linux-filenames.html#standards) (a-zA-Z0-9._-) are allowed
* { [ ( ) ] } are replaced by a dash (`-`). Everything else is replaced by an underscore (`_`)
* Unicode characters are translated, whenever possible, into an ASCII replacement. Otherwise, they are just ignored. For example, `Á` will be replaced by `A` (`ě` by `e`, `Ĭ` by `I`, and so on),<sup>2</sup> but 😀 (the smiley face) will be simply ignored. A few special signs will be translated into text, for instance, `£` will be replaced by `_pound_` and `€` by `EUR`. Translations are made via a [translation table](https://github.com/leo-arch/clifm/blob/master/src/cleaner_table.h)
* Filenames never start with a dash (`-`)
* Files named `.` and `..` are not allowed
* Append `.bleach` to one character long filenames
* Do not let a replacement filename start with a dot (hidden) if the original does not
* Max filename length is `NAME_MAX` (usually 255)

Modified filenames will be listed on screen asking the user for confirmation, allowing besides to edit (by pressing `e`) the list of modified filenames via a text editor.

If the replacement filename already exists, a dash and a number (starting from 1) will be appended. E.g.: `file-3`.

**NOTE**: For more information about Unix filenames consut the [resources page](https://github.com/leo-arch/clifm/wiki/Resources#nix-file-naming-conventions).

**Usage examples**:

Clean up a couple of files:
```sh
bb 12-17
```

or, to clean up only PDF files:
```sh
bb *.pdf
```

Since downloaded files are often a source of issues:
```sh
bb Downloads/*
```

<sup>1</sup> [pathchk(1)](https://linux.die.net/man/1/pathchk) is another useful tool when it comes to unsafe filenames. \
<sup>1</sup> Following the convention, the german vowels `ä`, `ö`, `ü` (and upper case variants) are translated as `ae`, `oe`, and `ue`, respectively.

---

#### **bd**

Arguments: **[QUERY]**

`bd` is the **backdir** function: it takes you back to the parent directory matching _QUERY_.

With no arguments, `bd` prints a menu with all parent directories relative to the current directory, allowing the user to choose an entry. Otherwise, it checks the absolute current directory against the provided query string (_QUERY_): if only one match is found, it automatically changes to that directory; if multiple matches are found, the list of matches is printed in a selection menu. If _QUERY_ is a directory name, `bd` just changes to that directory, be it a parent of the current directory or not.

Tab completion and suggestions are available for this function. 

**Example**:

Provided that the current directory is `/home/user/git/repositories/lambda`, entering `bd git` will take you immediatelly to `/home/user/git`.

Note that **there is no need to type the entire directory name**; if the query is unambiguous, only a few characters, and even just one, suffices to match the appropriate directory. In our example, `bd g` is enough to take you to `/home/user/git`, just as `bd h` will take you to `/home`.

**The query string could match any part of a directory name**: `bd er`, for instance, will take you to `/home/user`, since it is an unambiguous query.

Take a look also at the [fastback function](https://github.com/leo-arch/clifm/wiki/Introduction#fastback).

---

#### **bl**

Arguments: **FILE...**

Create symbolic links for each specified file (the user is prompted to enter a destination directory - tab completion is available).

For example, to create symbolic links in the directory `dir` for all PNG files in the current directory:

```sh
bl *.png
# Enter 'dir' in the prompt
```

> [!NOTE]
> Before 1.28.7, no prompt was provided, so that to create symbolic links in a directory other than the current one, the workaround was this:
>```sh
>s *.png
>cd dir
>bl sel
>```

---

#### **bm, bookmarks**

Please refer to the [bookmarks section](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks)

---

#### **br, bulk**

Arguments: **FILE... [:EDITOR]**

Bulk rename FILE(s)

Each filename will be copied to a temporary file, which will be opened via EDITOR (default associated application for plain text files if omitted), letting the user modify it. Once the file has been modified and saved, the modifications are printed on the screen and the user is asked for confirmation. Examples:

Bulk rename all files ending with .pdf in the current directory:

```
br *.pdf
```

or `br <TAB>` to choose from a list (mutli-selection is allowed)

Bulk rename all selected files:

```
br sel
```

or, using `vi`:

```
br sel :vi
```

NOTE: This built-in bulk rename function will not deal with deletions, replacements, filename conflicts and the like. For a smarter alternative use **qmv**(1).

---

#### **c, m, md, r**

`c`, `m`, `md`, and `r` commands are wrappers for **cp**(1), **mv**(1), **mkdir**(1), and **rm**(1) shell commands respectively. The exact shell commands run by each of these internal commands are the following:

| Internal command | Shell command | Observations |
| --- | --- | --- |
| `c` | `cp -iRp` | When using the `sel` keyword and no destiny is provided (`c sel`), `c` will copy selected files to the current directory. |
| `m` | `mv -i` | When using the `sel` keyword and no destiny is provided, `m` will move selected files to the current directory (i.e. `m sel` amounts to `m sel .`). Otherwise, whenever `sel` is not used, but just a source filename (and no destiny is provided), the `m` command behaves much like the [imv(1)](https://manpages.debian.org/bullseye/renameutils/imv.1.en.html) shell command (from the `renameutils` package), providing an interactive renaming function: it prompts the user to enter a new name using the source filename as base, so that it does not need to be typed twice. [Filename validation](https://github.com/leo-arch/clifm/wiki/Introduction#safe-filenames) is performed for new filenames. |
| `r` | `rm` (for files) and `rm -r` (for directories)<sup>1</sup> | Unless turned off (see below), the user is always prompted for confirmation. |
| `md` | `mkdir -p` | |

To use these commands without any of these arguments, or with any other argument you need, use the corresponding shell command. For instance, enter `cp -arf sel` instead of `c sel`. Of course, you can also write some [aliases](https://github.com/leo-arch/clifm/wiki/Customization#aliases) to use your preferred shell commands, for example, `c='cp -avp'`.

By default, the `c`, `m`, and `r` commands execute **cp**(1), **mv**(1), and **rm**(1) respectively in interactive mode to prompt the user before operations. Since this might sometimes be intrusive, it is possible to turn interactivity off in two different ways:

**a)** _For the current command only_: via the `-f, --force` switch. Example: `c -f sel`, `m -f sel`, or `r -f *`.

**b)** _Permanently_. Use the `cpCmd`, `mvCmd`, and `rmForce` options in the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file) to permanently set any of these commands to non-interactive mode.

If interactivity is enabled and the destination file exists, the user is prompted to choose how to proceed (`c` and `m` commands only). Available options are:

| Option | Shortcut | Description |
| --- | --- | --- |
| `yes` | `y` | Overwrite the _current_ file |
| `no` | `n` | Do not overwrite the _current_ file<sup>1</sup> |
| `all` | `a` | Overwrite _all remaining existing_ files, including the current one |
| `none` | `o` | Do not overwrite _remaining existing_ files, including the current one<sup>1</sup> |
| `skip` | `s` | Skip the _current_ file |
| `skipall` | `sa`/`k` | Skip _all remaining existing_ files, including the current one |
| `quit` | `q` |Stop processing (skip all remaining files) |

<sup>1</sup> Source files are copied/moved to unique destination names created by appending a dash (`-`) and a numeric suffix: e.g., a file named `foo` is copied/moved to `foo-1`, or `foo-2` if `foo-1` already exists.

**Note**: `skip`/`skipall` is available since version 1.28.3. In previous versions, `no` and `none` skip current/remaining files respectively.

**Clifm** supports `advcp`, `wcp`, and `rsync` to copy files (they include a progress bar). To use them instead of `cp` set the corresponding option (`cpCmd`) in the configuration file. If `advcp` is selected, the command used is `advcp -giRp` (or `advcp -gRp` for non-interactive mode). If `rsync` is selected instead, the command used is `rsync -avP`. `wcp` takes no argument.\
`advmv` is also supported to move files (to add a progress bar to `mv`). Use the `mvCmd` option in the configuration file to choose this alternative implementation of `mv`. In this case, the command used is `advmv -gi` (`advmv -g` for non-interactive mode).

<sup>1</sup> If the `TrashAsRm` option is set to `true` in the configuration file (or the `--trash-as-rm` option was specified in the command line), `r` amounts to `t` to prevent accidental deletions. See the [trash command](https://github.com/leo-arch/clifm/wiki/Introduction#t-trash).

---

#### **colors**

Print the list of currently used color codes (same as `cs preview`).

---

#### **cd**

Arguments: **[ELN/DIR]**

Change the current working directory to _ELN/DIR_.

Directories check order:
1. If no argument, change to the home directory (**HOME**, or, if **HOME** is not set, the sixth field of the entry corresponding to the current user in `/etc/passwd`)
2. If argument is an absolute path (begins with a slash character), or the first component is dot (`.`) or dot-dot (`..`), convert to canonical form (via **realpath**(3)) and, if a valid directory, change to it.
3. Check **CDPATH** environment variable and append `/DIR` to each of the paths specified here. If the result of the concatenation is a valid directory, change to it. 
4. Check directories in the current working directory. If a matching directory is found, change to it.

You can use either ELNs or a string to indicate the directory you want. E.g.: `cd 12` or `cd ~/media`. If `autocd` is enabled (default), `cd 12` and `cd ~/media` could be written as `12` and `~/media` respectively as well.

Unlike the shell **cd**(1) command, clifm's built-in `cd` function not only changes the current directory, but also lists its content (provided the option `AutoLs` is enabled, which is the default) according to a comprehensive list of [color codes](https://github.com/leo-arch/clifm/wiki/Customization#colors). By default, the output of `cd` is much like this shell command: `cd DIR && ls \-\-color=auto \-\-group\-directories\-first`.

Automatic file listing can be disabled either setting `AutoLs` to `false` in the configuration file or running **clifm** with the `-o` or `--no-autols` option.

---

#### **cl, columns**

Arguments: **[on, off]**

Toggle columns on/off.

---

#### **cmd, commands**

Show this list of commands. A more convenient way of getting information about **clifm** commands is via the interactive help plugin (depends on `FZF`), by default bound to the `ihelp` action name.

---

#### **config**

Arguments: **[edit [APP]] [dump] [reset] [reload]**

Use the `edit` subcommand to open/edit the main [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file) (<kbd>F10</kbd> key is also available). If an application is specified (for example `config edit vi`), it will be used to open the file (otherwise, the default associated program is used). Note that, since `edit` is the default action, it can be omitted: run `config` to open the configuration file, or `config vi` to open it using `vi`.

Reload the configuration file and update the current settings via the `reload` subcommand.

Use the `reset` subcommand to generate a fresh configuration file and create a backup copy of the old one (named `clifmrc.YYYYMMDD@HH:MM:SS`).

The `dump` subcommand prints all setttings (as defined in the main configuration file) with their current values. If a current value differs from the default value, the entry is highlighted and the default value is displayed in brackets.

**Note**: `edit` (though deprecated) can be used as well instead of `config`.

---


#### **cs, colorschemes**

Arguments: **[edit [APP]] [n, name] [p, preview] [check-ext] [NAME]**

| Command | Description |
| --- | --- |
| `cs` | List available color schemes |
| `cs COLORSCHEME` | Switch to the color scheme named COLORSCHEME |
| `cs name` / `cs n` | Print the current color shceme name |
| `cs preview` / `cs p` | Preview the current color scheme |
| `cs check-ext` | Check for file extension conflicts |
| `cs edit` | Edit the current color scheme<sup>1</sup> |

<sup>1</sup>The file is opened with `APP` if specified, or with the default associated application otherwise.

---

#### **d, dup**

Arguments: **FILE ...**

Duplicate the file _FILE_, where _FILE_ could be either a directory or a regular file. The user will be asked for a destiny directory. The duplicate filenames are generated by appending `.copy` to the basename of each source file. For example: `d /my/file` will copy `/my/file` to the directory selected by the user as `file.copy`. If `file.copy` already exists, an extra suffix will be added as follows: `file.copy-N`, where _N_ is a positive integer (starting at 1).

If **rsync**(1) is found, it will be used as follows: `rsync -aczvAXHS --progress`. Else, **cp**(1) will be used: `cp -a`.

---

#### **dh**

Arguments: **[QUERY] [PATH] [!ELN]**

With no parameters, it prints the directory history list.<sup>1</sup> To filter this list pass a query string: only entries matching this string will be displayed. In both cases, tab completion is available. For example: `dh down<TAB>` will list only those entries matching "down" (fuzzily, if `fuzzy-matching` is enabled).

To access a specific entry, you can pass the entry number preceded by an exclamation mark. For example, if you want the entry number 12, enter `dh !12` to change to the corresponding directory.

Finally, if an absolute path is passed as first parameter, `dh` works just as the `cd` command.

<sup>1</sup> Take a look at the [`j` command](#j-jc-jl-jp-je) as well. Both commands deal with the list of visited directories, but in slightly different ways: while `dh` deals with the list of the last `MaxDirhist` entries (as defined in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc), and including duplicates), the `j` command deals with the _ranked_ list of visited directories (excluding duplicates).

---

#### **ds, desel**

Arguments: **[*, a, all] [FILE...]**

Deselect one or more selected files.

If no parameter is provided, the user is prompted to either mark entries to be deselected or to edit the selections file via a text editor (to manually deselect files).

Use `*`, `a` or `all` to deselect all files at once. E.g., `ds *`.

You can also directly pass the files to be deselected as a parameters. For example, `ds myfile 24`.

Tab completion is available for this command. Type `ds <TAB>`, select the files to be deselected (with the <kbd>Tab</kbd> key), and then press <kbd>Enter</kbd>.

---

#### **exp**

Arguments: **[FILE ...]**

With no argument, export the list of files in the current working directory to a temporary file. Otherwise, export only those specified as further arguments: they could be directories, filenames, ELNs or some search expression like "*.c".

---

#### **ext**

Arguments: **[on, off, status]**

Toggle external commands on/off.

---

#### **f, forth**

Arguments: **[h, hist] [clear] [!ELN]**

The `forth` command works just like the [back function](https://github.com/leo-arch/clifm/wiki/Introduction#b-back), but it goes forward in the history record. Of course, you can use `f hist`, `f h`, `fh`, and `f !ELN`.

---

#### **fc**

Arguments: **[on, off, status]**

By default, **clifm** prints the number of files contained by listed directories next to directory names. However, since this is an expensive feature, It might be desirable, for example, when listing files in a remote machine, to disable this feature. Use the `off` option to disable it. To permanently disable it, use the `FilesCounter` option in the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file).

---

#### **ft, filter**

Arguments: **[unset] [[!]REGEX,=FILE-TYPE-CHAR]**

Filter the current list of files either by filename (using a regular expression) or file type (via specific file type characters).

With no argument, print the current filter. To remove the current filter use the `unset` option. To set a new filter enter `ft` followed by a query. For example:

| Command | Description |
| --- | --- |
| `ft !^\.` | Exclude hidden files |
| `ft !.*~$` | Exclude backup files (ending with a tilde) |
| `ft .*\.pdf$` | List only .pdf files |
| `ft ^D.*` | List only files starting with `D` |

To filter by file type instead of filename use the `=` keyword followed by a file type character. Examples:

| Command | Description |
| --- | --- |
| `ft !=d` | Exclude directories |
| `ft =l` | List only symlinks |
| `ft !=s` | Exclude socket files |

The complete list of file type characters can be found [here](https://github.com/leo-arch/clifm/wiki/Advanced#available-file-type-characters).

The filter will be lost at program exit. To permanently set a files filter use the `Filter` option (in the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file)). You can also use the `CLIFM_FILTER` environment variable (see below).

For more information about filtering files consult the [file filters section](https://github.com/leo-arch/clifm/wiki/Advanced#files-filters).

---

#### **fz**

Arguments: **[on, off]**

Toggle recursive directory sizes on/off (long view mode only)

---

#### **gd, group-dirs**

Arguments: **[first, last, false]**

Specify how to group directories. Supported values are:

`first`: Group directories before files.\
`last`: Group directories after files.\
`false`: Do not group directories at all.

If no argument is provided, the command will cycle through the three options.

> [!NOTE]
> This command is available since version 1.28.11. In previous versions, the command is `ff`/`dirs-first`, and no argument is taken: it just toggles directories-first on/off.

---

#### **hf, hh, hidden**

Arguments: **[on, off, first, last, status]**

With no argument, this command toggles the display of hidden files (filenames starting with a dot) on/off.

| Argument | Description |
| --- | --- |
| `on` | Display hidden files (sorted according to the current [sort method](#st-sort)). |
| `off` | Do not display hidden files |
| `first` | Display hidden files _before_ non-hidden files |
| `last` | Display hidden files _after_ non-hidden files |
| `status` | Print the current hidden file display setting |

---

#### **history**

Arguments: **[edit] [clear] [-n] [on, off, status, show-time]**

With no arguments, it shows the history list. If `clear` is passed as argument, it will delete all entries in the history file. Use `edit` to open the history file and modify it if needed. `-n` tells the history command to list only the last 'n' commands in the history list. Finally, you can temporarilly disable history (until you turn it on again) via `history off`.

To add timestamps, use the `show-time` subcommand. For example: `history show-time`, or `history show-time -10` to list only the last ten entries.

You can use the exclamation mark (<kbd>!</kbd>) to perform some history commands:

| Command | Description |
| --- | --- |
| `!<TAB>` | List history entries |
| `!!` | Execute the last command |
| `!n` | Execute the command number 'n' in the history list |
| `!-n` | Execute the `last - n` command in the history list |
| `!QUERY` | Execute the command starting with `QUERY`. Tab completion is available: `!QUERY<TAB>` |

---

#### **icons**

Arguments: **[on, off]**

Toggle icons on/off

**Note**: Depending on how the terminal renders icons, the apparent space between icons and filenames may not be the most appropiate. This space can be adjusted using the `IconsGap` option in the configuration file. Valid values are `0`, `1` (default), and `2`.

---

#### **j, jc, jl, jp, je**

Arguments:

| Command | Argument |
| -- | -- |
| **j** | `[--purge [NUM]] [--edit [APP]] [QUERY]...` |
| **jc** | `[QUERY]...` |
| **jl** | `[QUERY]...` |
| **jp** | `[QUERY]...` |
| **je** | `[APP]` (short for `j --edit`) |

`j` is the fastest way of using `Kangaroo`, a directory jumper function used to quickly navigate through the jump database (_i.e._ a database of visited directories).

**Note**: For a more detailed description of `Kangaroo`'s internal workings see the [Kangaroo frecency algorithm](https://github.com/leo-arch/clifm/wiki/Specifics#kangaroos-frecency-algorithm) section.

Basic usage of the `j` command:

| Command | Example | Description |
| --- | --- | --- |
| `j` | `j` | List the entries in the jump database, printing 1) the order number of the corresponding entry, 2) the number of visits, 3) the days since the first visit, 4) the hours since the last visit, 5) the rank value, and 6) the directory name itself. An asterisk next to the rank value means that the corresponding directory is bookmarked, the current working directory in some workspace, or pinned |
| `j STR` | `j d` | Search for _STR_ in the database and cd to the best ranked matching entry. `j down` will probably take you to `/home/user/Downloads`, provided this directory has been already visited and is the best ranked match in the database. Bear in mind that if _STR_ is an actual directory, `Kangaroo` will just cd to it without performing any query |
| `j STR STR` | `j et mo` | Multiple query strings could be passed to the function. For instance, `j et mo` will first check for `et` in the jump database and then will further filter the search using the second parameter: `mo`. It will most probably take you (again, provided the directory has been already visited and is the best ranked match) to `/etc/modprobe.d` directory |
| `j STR/` | `j src/` | Search for an entry in the database whose _last_ path segment contains `STR`. Let's suppose we have two entries matching `src` in the database: `/media/src/images` and `/home/user/Downloads/clifm/src`. If the first entry is better ranked than the second, `j src` will match this first entry. However, if what you really want is the second entry, appending a slash to the query string instructs `Kangaroo` to only match entries having `src` in the _last_ path segment, here `/home/user/Downloads/clifm/src` |
| `j STR\` | `j src\`<sup>1</sup> | Search for an entry in the database whose _first_ path segment contains `STR` | 

<sup>1</sup> Both the slash and te backslash could be used together in one command. For example, `j a\ b/` tells `Kangaroo` to search for an entry whose first path segment contains `a` and whose last segment contains `b`.

**NOTE**: Since it is not always obvious or easy to know where exactly a query string will take you, **clifm** will print, at the right of the cursor, the path matched by `Kangaroo` as you type. If the suggested path is the actually intended path, press <kbd>Right</kbd> or <kbd>Ctrl+f</kbd> to accept the suggestion. Otherwise, it will be ignored. You can also use tab completion to print the list of matches for the current query string. For example: `j - c`<kbd>TAB</kbd> to list all entries in the directory history list containing a dash (`-`) and a `c`.

**NOTE 2**: To prevent directories from being added to the database, use the [DirhistIgnore](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file) option in the main configuration file.

<p align="center"><img src="https://i.postimg.cc/T293np07/jcmd-suggestion.png"></p>

`j` accepts four modifiers:

| Modifier | Description |
| --- | --- |
| `e` | Edit |
| `p` | Parent |
| `c` | Child |
| `l` | List | 

Thus,

`je` will open the jump database to be edited if needed.

`jp` will do the same as `jc` but for _parent_ directories.

`jc` will search for files querying only _child_ directories relative to the current working directory.

Finally, `jl` prints the matches for the given query string(s), but without changing the current directory. Examples:

| Command | Description |
| --- | --- |
| `je` (same as `j --edit`) | Open the jump database to be edited<sup>1</sup> |
| `jp foo` | Jump to the best ranked _parent_ directory matching `foo` |
| `jc bar test` | Jump to the best ranked _child_ directory matching both `bar` and `test` |
| `jl foo` | Print all entries in the database matching the word "foo" |

To shrink the database use the `--purge` option. Without parameters, non-existent (un-stat'able directories) are removed from the database. If a numeric parameter is passed, instead, all entries ranked below this number will be removed. For example, to remove all entries ranked below 100: `j --purge 100`.

<sup>1</sup> `je` and `j --edit` can be used to manually edit the database file. This is useful, for example, to remove a specific directory from the database: remove the corresponding line, save, and quit the editor. Bear in mind that, if the directory is in the directory history (see the [`dh` command](https://github.com/leo-arch/clifm/wiki/Introduction#dh)), it will not be removed from the jump database.

#### Excluding and keeping directories

To prevent a directory from being added to the jump database (including the directory history), use the `DirhistIgnore` option in the [main configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc).

To mark a directory as permament (indefinitely keep it in the database), follow any of these procedures:

a. Bookmark it.\
b. (Since version `1.17`) Edit the jump database (via either `je` or `j --edit`) and prepend a plus sign (`+`) to the corresponding entry. Example:

```sh
4690:1660605257:1707070662:/home/user
+1572:1660608801:1707073747:/home/user/git/cool_project
351:1660608842:1706764372:/home/user/Downloads
```

**NOTE**: An alternative way of navigating the jump database is using the [jumper plugin](https://github.com/leo-arch/clifm/blob/master/plugins/jumper.sh) (located in the plugins directory and bound by default to the `++` action name), which uses `FZF` to enable fuzzy searches. Enter `++` to perform a fuzzy search over the jump database.

---

#### **k**

Toggle follow-symbolic-links on/off (<kbd>Alt+Plus</kbd> is also available)..

---

#### **kk**

Toggle max-filename-len on/off (<kbd>Ctrl+Alt+l</kbd> is also available).

---

#### **kb, keybinds**

Arguments: **[list] [bind FUNCTION] [edit [APP]] [conflict] [reset] [readline]**

With no argument (of if the argument is `list`), this command prints the current keybindings and their associated functions.

This is [the list of default keybindings](https://github.com/leo-arch/clifm/wiki/Introduction#keybindings). Use the `bind` subcommand (since 1.21.3) to customize them to your liking.

Type `kb bind <TAB>` to get the list of available functions.

Enter `kb bind FUNCTION` to set FUNCTION to a new keybinding. For example, `kb bind previous-dir` to set a new keybinding for the `previous-dir` function. You'll see a little prompt: press the key combination you want to associate to the specified function and then press <kbd>Enter</kbd>. While in this prompt, press <kbd>Ctrl+d</kbd> to abort or <kbd>Ctrl+c</kbd> to clear the line. 

To manually edit the [keybindings file](https://github.com/leo-arch/clifm/blob/master/misc/keybindings.clifm), use the `edit` option (the file will be opened with `APP`, if specified, or with the default associated application otherwise).

To unbind a function run `kb edit` and comment out the corresponding entry. Note that some functions may have several entries, binding them to different keybindings: comment them out all if required.

If you somehow messed up your keybindings, you can check for keybinding conflicts with the `conflict` subcommand, or use the `reset` subcommand to create a fresh keybindings file.

To see a list of the readline keybindings, use the `readline` option. For more information consult the [readline page](https://github.com/leo-arch/clifm/wiki/Customization/#readline-keybindings).

---

#### **l, le**

Create (`l`) and edit (`le`) symbolic links. Examples:

```sh
l file.zst link
```

This command creates a symbolic link to `file.zst` named `link`. If the link name is omitted (here `link`), the symbolic link is created as `target_basename.link` (in this example, `file.zst.link`) in the current directory.

By default, the link target is created literally (like `ln -s` would). The link creation mode can be set via the `LinkCreationMode` option in the configuration file. Available modes are: `absolute`, `relative` (like `ln -rs` would), and `literal` (default).

> [!NOTE]
> Since 1.27.9, the default creation mode is `relative`. This prevents breaking user expectations: in literal mode, `l file dir/link` creates `dir/link` as a broken symbolic link, since it literaly points to `file`, which does not exist (or is not the file the user intended). In relative mode, by contrast, the same command makes `dir/link` point to `../file`, which is most likely what the user wanted.

To edit a symbolic link target use the `le` command as follows:

```sh
le mylink
```
The user is prompted to enter a new link target using the current target as template.

To create multiple symolic links at once, use the [`bl` command](https://github.com/leo-arch/clifm/wiki/Introduction#bl).

---

#### **ll, lv**

Toggle [long/detail view mode](https://github.com/leo-arch/clifm/wiki/Common-Operations#longdetail-view-mode) (<kbd>Alt+l</kbd> is also available)

---

#### **lm**

Arguments: **[on, off]**

Toggle the light mode on/off. This option, aimed to make file listing faster than the default mode, is especially useful for really old hardware or when working on remote machines. For more details see the [light mode](https://github.com/leo-arch/clifm/wiki/Specifics#light-mode) section.

---

#### **log**

Arguments: **[cmd, msg [list, on, off, status, clear]]**

Manage the program logs, either message or command logs.

Use `on`, `off`, and `clear` and `status` to enable, disable, clear logs, and query the current status of the log function, either for commands or for messages. For example: `log cmd on`, to enable command logs, or `log msg status` to query the status of the message logs.

If logs are enabled, they are written to the [logs file](https://github.com/leo-arch/clifm/wiki/Specifics#logs-file) (usually `~/.config/clifm/profiles/PROFILE/log.clifm`). This file contains two kinds of logs: messages, and commands.

1. Message logs are just a record of errors and warnings generated by **clifm**.

These logs have the following form:

```sh
m:[DATE] MSG
```

Enable these logs via the `LogMsgs` option in the configuration file, or the `log msg on` command.

2. Command logs are just a record of commands entered in the command line. These logs have this form:

```sh
c:[DATE] CURRENT_DIRECTORY:CMD
```

Enable command logs using the `CmdLogs` option in the configuration file, or the `log cmd on` command.

---

#### **media**

**NOTE**: This command is Linux-specific

List available storage devices and mount/unmount the selected one using either [udevil](https://github.com/IgnorantGuru/udevil) or [udisks2](https://github.com/storaged-project/udisks) (at least one of these must be installed. `udevil` will be preferred over `udisks2`). If the device is unmounted, it will be automatically mounted, and if mounted, it will be automatically unmounted.

Though mountpoints are determined by the mounting application itself (`udevil` or `udisks2`), **clifm** will automatically cd to the corresponding mountpoint whenever the mount operation was successful.

When unmounting, and if the current directory is inside the mountpoint, **clifm** will attempt to cd to the previous visited directory, and, if none, to the home directory, before unmounting the device.

To get information about a device, enter and `i` followed by the ELN of the desired device. For example: `i12`.

**NOTE**: If you experience some issue mounting `exFAT` filesystems when using `udevil`, consult https://github.com/IgnorantGuru/udevil/issues/89

---

#### **mf**

Arguments: **[NUM, unset]**

List only up to _NUM_ files (valid range: >= 0). Use `unset` to remove the limit (default). An indicator (listed_files/total_files) will be printed below the list of files whenever some file is excluded from the current list (e.g. 20/310). Note however that though some files are excluded, all of them are loaded anyway, so that you can still perform any valid operation on them. For example, even if only 10 files are listed, you can still search for ALL symbolic links in the corresponding directory using the appropriate command: `/* -l`.

If no argument is provided, `mf` just prints the current value.

---

#### **mm, mime**

Arguments: **[open FILE] [info FILE] [edit [APP]] [import]**

This is `Lira`, **clifm**'s builtin file opener.

Use the `open` subcommand to open _FILE_ with the default associated application. Note that, since `open` is the default action, it can be omitted: `mm FILE`. This command is the same as `open FILE` (or `o FILE` in its abbreviated form), or just `FILE` (if `auto-open` is enabled).

The `info` subcommand displays metadata and application matches for the file FILE: its name and MIME type, the application chosen to open it, and the preview application. Each application line includes a tag (`match: ...`) showing whether the selection was made by the file name or by its MIME type. A second tag (`source: ...`) displays the [source of the MIME type](https://github.com/leo-arch/clifm/wiki/Specifics#a-note-about-mime-types). The output is intended to help users understand why a particular app was selected and to make it easy to verify or troubleshoot association rules.

The `edit` subcommand allows you to edit and customize the MIME list file. For example, if a file has no default associated application, first get its MIME info (running `mm info FILE`), and then add a value for it to the MIME list file using the `edit` option (`mm edit` or <kbd>F6</kbd>). See the [file opener](https://github.com/leo-arch/clifm/wiki/Specifics#file-opener) section for information about the mimelist file syntax.

Finally, via the `import` subcommand **clifm** will attempt to import MIME associations from the system (checking those paths specified by the [Freedesktop specification](https://specifications.freedesktop.org/mime-apps-spec/mime-apps-spec-latest.html)). If at least one association is successfully imported, it will be stored as `mimelist.clifm.XXXXXX`, where `XXXXXX` is a random six characters alphanumerical string. Afterwards, you can add these new associations to your mimelist file using the `mm edit` command.

---

#### **mp, mountpoints**

List available mountpoints and change the current working directory to the selected mountpoint.

---

#### **msg, messages**

Arguments: **[clear]**

With no arguments, prints the list of messages in the current session. The `clear` option tells **clifm** to empty the messages list.

---

#### **n, new**

Arguments: **[FILE[@TEMPLATE], DIR/]...**

Create new files and/or directories.

Filenames ending with a slash (`/`) are created as directories, otherwise, as empty regular files. For example, let's create a regular file named `myfile` and a directory named `my dir`:

```sh
n myfile mydir/
```

**Parent directories are created automatically if they do not exist**. For instance, if you run `n dir/file` on an empty directory, the directory `dir` is created before creating the regular file `file`. 

If no filename is specified (same a <kbd>Alt+n</kbd>), the user is prompted to enter one.

#### File templates

> [!NOTE]
> This feature is available since version `1.22.10`.

#### 1. Automatic templates

New regular files are created from a template file if:

**a**. The file to be created has a filename extension (e.g., `file.html`).\
**b**. A file named like this extension, here `html`, exists in the templates directory.

> [!NOTE]
> The templates directory is **$CLIFM_TEMPLATES_DIR**, **$XDG_TEMPLATES_DIR**, or `~/Templates`, in this precedence order.

If both conditions are met, running `n file.html` creates a new file named `file.html`, which is a copy of the `html` file in the templates directory.

#### 2. Explicit templates

If a filename is followed by the expression `@TEMPLATE`, where TEMPLATE is any regular file found in the templates directory, the file is created as a copy of the corresponding file template. E.g., the command `n file.sh@my_script.sh`, creates the file `file.sh` as a copy of the file `my_script.sh` in the templates directory.

> [!TIP]
> Tab completion is available for explicit templates: `n file@<TAB>`.

By way of example:

1. Create the file `~/Templates/sh` with the following content:

```sh
#!/bin/sh


exit 0
```

2. Run this command:

```
n file.sh
```
Or, using now an explicit template:
```
n file.sh@sh
```

If the command is successful, `file.sh` is created as a copy of `~/Templates/sh`.

> [!TIP]
> Note that template names are not limited to actual file extensions: you can name your templates whatever you like (with any content you want) provided new files are created using the template name as extension. E.g., `n file.my_super_cool_template`. In this way, you can use as many templates as you wish.

#### Safe filenames

Filename validation is performed on new filenames before creation/modification using a set of different checks. If a name fails any check, the user is warned and asked to confirm.

Available checks:

1. Starts with a dash (`-`): command option flags collision
2. Is a reserved keyword/expression (internal): fastback (`...`), ELN/range (`12`, `1-45`), and MIME/file type expansion (`@query`, `=x`)
3. Contains leading or trailing whitespaces
4. Contains a leading tilde
5. Contains embedded control characters (`0x00-0x1f` in the ASCII table)
6. Contains invalid UTF-8 bytes (`0xc0`, `0xc1`, `0xf5`-`0xff`)
7. It is too long (longer than **NAME_MAX**, typically 255 bytes)
8. Contains embedded shell meta-characters (``*?[]<>|(){}&=`^!\\;$``)
9. Contains characters outside the [POSIX Portable Filename Character Set](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap03.html#tag_03_281) (`a-zA-Z0-9._-`)

The set of checks to be performed is controlled by the `SafeFilenames` option in the configuration file. This option supports the following values:

| Value | Description |
| --- | --- |
| `false` | No check is performed |
| `basic` | Only basic checks (1-7 above) are performed (this is the default) |
| `strict` | `basic` + disallow shell metacharacters (check 8) |
| `posix` | `basic` + only characters in the POSIX Portable Filename Character Set are allowed (check 9) |

For more information about safe filenames consult https://dwheeler.com/essays/fixing-unix-linux-filenames.html.

> [!NOTE]
> `SafeFilenames` is available since version 1.26.5. In older versions, checks 1, 2, 5, 7-8 are always executed.

---

#### **net**

Arguments: **[NAME] [list] [edit [APP]] [m, mount NAME] [u, unmount NAME]**

**1. The configuration file**

The `net` command manages connections to remote filesystems via a samba-like configuration file (`$HOME/.config/clifm/profiles/PROFILE/nets.clifm`). Here you can specify multiple remotes and options for each of these remotes.<sup>1</sup> The syntax of this file is as follows:

| Option | Values | Example | Description |
| --- | --- | --- | --- |
| `[NAME]` | | `[smb_work]` | A custom name for the remote |
| `Comment` | A nice descriptive comment | `Comment=Work samba share` | Descriptive and short line describing the remote |
| `Mountpoint` | `/path/to/mountpoint` | `Mounpoint=~/.config/clifm/mounts/smb_work` | The path where the remote will be mounted |
| `MountCmd` | `CMD` | `MountCmd=sudo mount.cifs //111.111.111.111/share %m -o ...`<sup>1</sup> | The complete command used to mount the remote |
| `UnmountCmd` | `CMD` | `UnmountCmd=sudo umount %m`_<sup>1</sup> <sup>2</sup>_ | The complete command used to unmount the remote |
| `AutoMount` | Boolean | `AutoMount=true` | If true, mount this remote at startup |
| `AutoUnmount` | Boolean | `AutoUnmount=false` | If true, unmount this remote at exit |

<sup>1</sup> `%m` is used as a placeholder for `Mountpoint`. `%m` will be replaced by the value of `Mountpoint`. \
<sup>2</sup> If running **clifm** as a normal, unprivileged user, you will probably need to run the mount and unmount commands as root. 

**1.a. Mounting remote filesystems**

In this case, just a few examples are enough:

**a)** A Samba share:

```ini
[samba_share]
Comment=My samba share
Mountpoint="~/.config/clifm/mounts/smb_share"
MountCmd=sudo mount.cifs //192.168.0.26/samba_share %m -o mapchars,credentials=/etc/samba/credentials/samba_share
UnmountCmd=sudo umount %m
AutoUnmount=false
AutoMount=false
```

**b)** A SSH filesystem (sshfs):

```ini
[ssh_share]
Comment=My ssh share
Mountpoint="/media/ssh"
MountCmd=sshfs user@192.168.0.26: %m -C -p 22
UnmountCmd=fusermount3 -u %m
AutoUnmount=true
AutoMount=false
```

> [!TIP]
> When mounting a slow filesystem (say, an FTP server), it is recommended to set an [autocommand](https://github.com/leo-arch/clifm/wiki/Specifics#autocommands) for the corresponding mountpoint disabling some **clifm** features that might slow things down. Open the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc) (enter `config` or press <kbd>F10</kbd>), go to the AUTOCOMMANDS section and add a new autocommand. For example:
>
> ```sh
> autocmd ~/mounts/my_ftp_server/** lm=1,fc=0
> ```
>The light mode (`lm`) prevents some files processing, and the filescounter (`fc`) is expensive: disable it.

**1.b. Mounting local filesystems**

Though originally intended to manage remote filesystems, `net` can also manage **local filesystems**. Just provide the appropriate mount and unmount commands.

Since the device name assigned by the kernel might change accross reboots (specially when it comes to removable drives), it is recommended to mount using the device's `UUID` (_Universal Unique Identifier_) instead of its drive name. For example: 

```sh
MountCmd=sudo mount -U c98d91g4-6781... %m
```

Here's an example of how to set up `net` to mount USB devices, one with a FAT filesystem, and another one with an ISO9660 filesystem:

```ini
[Sandisk USB]
Comment=Sandisk USB drive
Mountpoint="/media/usb"
MountCmd=sudo mount -o gid=1000,fmask=113,dmask=002 -U 5847-xxxx %m
UnmountCmd=sudo umount %m
AutoUnmount=false
AutoMount=false

[Kingston USB]
Comment=Kingston USB drive
Mountpoint="/media/usb2"
MountCmd=sudo mount -t iso9660 -U 2020-10-01-15-xx-yy-zz %m
UnmountCmd=sudo umount %m
AutoUnmount=false
AutoMount=false
```

> [!NOTE]
> The `gid`, `fmask`, and `dmask` options are used to allow the user to access the mountpoint without elevated privileges. 

If the device data is unknown, as it often happens when it comes to removable devices, you should use the [`media` command](https://github.com/leo-arch/clifm/wiki/Introduction#media) instead.

**2. The command syntax**

| Option | Example | Description |
| --- | --- | --- |
| | `net` (or `net list`) | List the configuration for each remote available in the configuration file | 
| `edit` | `net edit` | Edit the remotes configuration file. If no further argument is specified, the file will be opened with the current file opener. However, you can pass an application as second parameter to open the configuration file. Example `net edit nano` |
| `m, mount NAME` | `net m smb_work` | If not already mounted, mount the remote named `smb_work` using the mount command and the mounpoint specified in the confifuration file, and automatically cd to the corresponding mountpoint. Since `mount` is the default action, it can be omitted: `net smb_work` |
| `u, unmount NAME` | `net u smb_work` | Unmount the remote named `smb_work` using the unmount command specified in the configuration file. Tab completion is available for this function too |

**NOTE**: If you only need to copy some files to a remote location (including mobile phones) without the need to mount the resource, you can make use of the [cprm.sh](https://github.com/leo-arch/clifm/blob/master/plugins/cprm.sh) plugin, bound by default to the `cr` action. Set up your remotes (`cr --edit`) and then send the file you want (`cr FILE`). That's all.

---

#### **o, open**

Arguments: **FILE [APPLICATION]**

Open _FILE_ with the default associated application.

_FILE_ can be either a directory (in which case `o` works just like the `cd` command), a regular file, or a symbolic link to either of the two. For example: `o 12` (or simply `o12`), `o filename`, `o /path/to/filename`.

> [!TIP]
> If `AutoOpen` is enabled (default), the command name (either `o` or `open`) can be omitted, in such a way that running `FILE` is equivalent to `o file`.

By default, files are opened with the default application associated to them via `Lira`, the builtin file opener (see the [mime command](https://github.com/leo-arch/clifm/wiki/Introduction#mm-mime) for more information). However, if you want to open a file with a different application, use the [ow command](#ow-elnfilename-application), or add the application name as second parameter, e.g. `o 12 leafpad`.

> [!TIP]
> To verify what application would be used to open a specific file, use the [`mm info` command](https://github.com/leo-arch/clifm/wiki/Introduction#mm-mime) on the corresponding file.

If you want to run the program in the background, add the ampersand character, as usual: `o 12 &`, `o 12&`, `o12&`, or (if auto-open es enabled) just `12&`.

If the file to be opened is an archive/compressed file, the archive function (see the [ad command](https://github.com/leo-arch/clifm/wiki/Introduction#ac-ad)) will be executed instead.

---

#### **oc**

Arguments: **ELN/FILE ...**

Standing for `ownership changer`, `oc` allows you to interactively edit ownership of files passed as arguments.

A new prompt is displayed using the actual ownership of the file(s) to be edited as template. If editing multiple files _with different ownership_, only common ownership (both user and primary group) is set in the ownership template. Example:

```sh
oc 12
Edit file ownership (Ctrl+d to quit)
> root:root
```

Once in the prompt, supported values are: `user`, `user:group`, and `:group` (ID numbers are supported as well).

Examples:

| Command | Description |
| --- | --- |
| `root` or `0` | Change user to `root` |
| `:video` or `:981` | Change primary group to `video` |
| `peter:audio` or `1000:986` or `peter:986` or `1000:audio` | Change user to `peter` and primary group to `audio` |

Recursion is not supported. Use **chown**(1) with the `-R` flag instead.

Use the [`pc` command](#pc-elnfile-) to edit files permissions.

---

#### **opener**

Arguments: **[default] [APP]**

With no argument, prints the currently used file opener (by default, `Lira`, clifm's built-in opener). Otherwise, set _APP_ as opener or, if `default` is passed instead, use `Lira`.

---

#### **ow**

Arguments: **ELN/FILENAME [APP]**

If no application is specified, print a list of available applications associated to _ELN/FILENAME_ (either via its MIME type or filename), allowing the user to choose one of these applications, and then open the file with the selected application. In simple words, this is what in most GUI file managers is called `Open with...`. Available applications are taken from the [MIME list file](https://github.com/leo-arch/clifm/blob/master/misc/mimelist.clifm), and only actually installed applications are listed.

This command supports tab completion: type `ow filename <TAB>` and those applications able to open _FILENAME_ will be listed.

---

#### **p, prop**

Arguments: **ELN/FILE ...**

Print file properties for _ELN/FILE_. The output of this function is much like the combined output of `ls -l` and `stat` shell commands.

By default, directories size is not shown. Use `pp` instead of just `p` to print directories size as well (it could take longer depending on the directory's content).

Note that, unlike `p`, `pp` always follows symlinks. In case of symbolic links to directories, however, `p` prints information about the link _target_ if FILE ends with a slash. Otherwise, information about the link _itself_ is provided.

**The P Time Style**

The time style used by the `p` command to display file time information can be customized via the the `--ptime-style` command-line switch, the `PTimeStyle` option in the configuration file, and the **PTIME_STYLE** environment variable (in this order of precedence).

Valid styles are: **default**, **iso**, **long-iso**, **full-iso**, **full-iso-nano**, and **+FORMAT** (FORMAT is interpreted like in [**strftime**(3)](https://linux.die.net/man/3/strftime)). Nano-second precision is available via the `%N` modifier (like in **date**(1)). If unset, it defaults to `+%Y-%m-%d %H:%M:%S.%N %z`.

---

#### **pc**

Arguments: **ELN/FILE ...**

Standing for `permissions changer`, `pc` allows you to interactively edit file permissions of files passed as arguments (only [traditional Unix permissions](https://en.wikipedia.org/wiki/File-system_permissions#Traditional_Unix_permissions) are supported).

A new prompt is displayed using the actual permissions (in symbolic notation) of the file(s) to be edited as template. If editing multiple files _with different sets of permissions_, only shared permission bits are set in the permissions template.

Bear in mind that, if editing multiple files at once, say `pc sel` or `pc *.c`, the new permission set will be applied to all of them.

Both symbolic and octal notation for the new permission set are allowed. Example:

```sh
pc 12
Edit file permissions (Ctrl+d to quit)
> rw-------
```

In this example, as seen in the permissions template, the file whose ELN is 12 has read/write permissions for the file owner, while none for group and others. To change these permissions edit the template. For instance, if we want to make the file executable by the owner of the file and the group:

```sh
> rwx--x---
``` 

or, using octal notation:

```sh
> 710
```

Recursion is not supported. Use **chmod**(1) with the `-R` flag instead.

If you just need to toggle the executable permission bit on a file, you can use the [`te` command](#te-files).

Use the [`oc` command](#oc-elnfile-) to edit files ownership.

---

#### **pf, profile**

Arguments: **[list] [set, add, del PROFILE] [rename PROFILE NEW_NAME]**

With no arguments, prints the name of the currently used profile. Use the `list` option to list available profiles. To switch, add, delete or rename a profile, use the `set`, `add`, `del`, and `rename` options respectively.

Bear in mind that, when switching profiles, command-line arguments will be ignored.

---

#### **pg, pager**

Arguments: **[on, off, once, status, NUM]**

Run or set `Mas`, the built-in files pager.

With no parameter, just run the pager (<kbd>Alt+0</kbd> is also available).

If set to `on`, run the pager whenever the list of files does no fit on the screen.

Set it to any positive integer greater than 1 to run the pager only when the number of files in the current directory is greater than or equal to this value, say 1000. 1 amounts to `on` and 0 to `off`.

Set to `once` to run the pager only once (overwriting whatever was its previous value).

While paging, the following keys are available:

<kbd>?</kbd>, <kbd>h</kbd>: Help
<kbd>Down arrow</kbd>, <kbd>Enter</kbd>, <kbd>Space</kbd>: Advance one line
<kbd>Page down</kbd>: Advance one page
<kbd>q</kbd>: Stop paging (without printing remaining files)
<kbd>c</kbd>: Stop paging (printing remaining files)

**Note**: To scroll lines up use whatever your terminal emulator has to offer (e.g.: mouse scrolling or some keybinding)

By default, the pager lists files using the current listing mode (long or short). Use `PagerView` in the configuration file (or `--pager-view` in the command line) to force the use of a specific mode. Possibles values:

`auto`: Use the current listing mode (default) \
`long`: List files in long view \
`short`: List files in short view

**Note**: An alternative pager is also available via the [pager.sh](https://github.com/leo-arch/clifm/blob/master/plugins/pager.sh) plugin, bound by default to the `gg` action. To run it, enter `gg`.

---

#### **pin**

Arguments: **[FILE/DIR]**

Pin a file or a directory to be accessed later via the comma (`,`) keyword. For example, run `pin mydir` and then access `mydir` as follows: `cd ,` where the comma is automatically expanded to the pinned file, in this case `mydir`. The comma keyword could be used with any command, either internal or external, e.g, `ls ,`.

With no arguments, the `pin` command prints the current pinned file, if any. If an argument is given, it will be taken as a filename to be pinned. Running this command again, frees the previous pinned files and sets a new one. In other words, only one pin is supported at a time.

An easy alternative to create as many pins or shortcuts as you want, and how you want, is to use the [alias function](https://github.com/leo-arch/clifm/wiki/Customization#aliases). [Bookmarks](https://github.com/leo-arch/clifm/wiki/Common-Operations#bookmarks) could also be used to achieve a very similar result.

At program exit, the pinned file is written to a file in the configuration directory (as `.pin`) to be loaded in the next session.

---

#### **prompt**

Arguments: **[set NAME, list, edit [APP], reload, unset]**

The `prompt` command is an easy means of temporarily changing the current prompt. Enter `prompt` or `prompt list` to list available prompts (taken from the [prompts file](https://github.com/leo-arch/clifm/blob/master/misc/prompts.clifm): `$HOME/.config/clifm/prompts.clifm`).

To try a new prompt issue this command: `prompt set cool_prompt`. The current prompt will be changed to `cool_prompt`. Note that, since `set` is the default action, it can be omitted: `prompt cool_prompt`.

Use the `edit` parameter to edit prompts to your liking (opening the file with `APP` if specified, or with the default associated application otherwise). The current prompt will be automatically updated to reflect the changes.

You can permanently set your cool prompt in the color schemes file (via the `cs edit` command): set the `Prompt` line to whatever you like, either a prompt code or a prompt name (as defined in the prompts file). For example, `Prompt="\x1b[0m\$ > "` or `Prompt="cool_prompt"`.

Consult the [prompt section](https://github.com/leo-arch/clifm/wiki/Customization#the-prompt) for more information.

---

#### **q, quit, exit**

Gracefully quit **clifm**.

---

#### **rf, refresh**

Refresh the screen, that is, reprint files in the current directory and update the prompt (<kbd>Ctrl+l</kbd> is also available). If the current directory is not accessible for any reason, `rf` will go up until it finds an accessible one, and  then will change to that directory.

---

#### **rl, reload**

Reload all settings, except those passed as command-line arguments, from the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file).

---

#### *rr*

Arguments: **[DIR] [:EDITOR]**

Remove files and/or directories in bulk using a text editor.

`rr` sends all files in _DIR_ (or in the current directory if _DIR_ is omitted) to a temporary file and opens it using _EDITOR_ (or the default associated application for `text/plain` MIME type if _EDITOR_ is omitted).

Once in the editor, remove the lines corresponding to the files you want to delete, save changes and close the editor. Removed filenames will be listed and the user asked for confirmation to actually remove these files. 

An alternative way of removing files in bulk is via the selection function: [select a few files here and there](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection), and then enter `r sel`.

---

#### **s, sel**

Arguments: **[-i/--invert] [FILE...] [[!]PATTERN] [-filetype] [:PATH]**

Consult the [selecting files](https://github.com/leo-arch/clifm/wiki/Common-Operations#selection) section.

---

#### **sb, selbox**

Show the elements currently contained in the Selection Box.

---

#### **st, sort**

Arguments: **[METHOD] [rev]**

With no argument, print the current sort order. Else, set the sort order to _METHOD_, where _METHOD_ is one of: 

| Number | Reference |
| --- | --- |
| 0 | `none` |
| 1 | `name` |
| 2 | `iname` (case-insensitive) (since 1.28.16) |
| 3 | `size` |
| 4 | `atime` |
| 5 | `btime` |
| 6 | `ctime` |
| 8 | `mtime` |
| 9 | `version` |
| 9 | `iversion` (case-insensitive) (since 1.28.16) |
| 10 | `extension` |
| 11 | `iextension` (case-insensitive) (since 1.28.16) |
| 12 | `inode` |
| 13 | `owner` |
| 14 | `group` |
| 15 | `blocks` (since `1.17.11`) |
| 16 | `links` (since `1.17.11`) |
| 17 | `type` (since `1.20.1`) |

Both numbers and names are allowed. Example: `st 3` or `st size`.

Methods `13` and `14` sort by owner and group ID **names** _if using ID names in long-view_ (see the `PropFields` option in the configuration file). Otherwise, ID **numbers** are used.

By default, files are sorted from less to more (e.g.: from `a` to `z` - if sorting by `name` or `version`). Use the `rev` option to invert this order. E.g.: `st rev` or `st atime rev`. Switch back to the previous ordering running `st rev` again.

The <kbd>Alt+z</kbd> and <kbd>Alt+x</kbd> keybindings can be used to switch back and forth respectively between sort orders.

**NOTE**: Only `none`, `name`, `iname`, `version`, `iversion`, `extension`, `iextension`, `inode`, and `type` are supported in [light mode](https://github.com/leo-arch/clifm/wiki/Specifics#light-mode).

To permanently set the sort order use the `Sort` option in the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc).

**TIP**: Take a look at the [configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc) for extra sort options (`PrioritySortChar` (since 1.23.3), `ShowHiddenFiles`, and `GroupDirs`).

---

#### stats

Print statistics (such as number of directories, executable files, SUID, SGID, other-writable files, etc) for files in the current directory.

---

#### **t, trash**

Arguments: **[ELN/FILE ... n] [list] [clear, empty] [del [FILE ...]]**

Move specified files to the trash can. E.g. `t file1 file2`.

With no argument (or by passing the `list` subcommand), it prints the list of currently trashed files. The `clear` (or `empty`) subcommand removes all files from the trash can, while the `del` subcommand lists trashed files allowing you to remove one or more of them (tab completion is avaiable for the `del` parameters to list currently trashed files). To restore a trashed file, use the [u command](https://github.com/leo-arch/clifm/wiki/Introduction/#u-untrash--a-all-files).

The trash directory is `$XDG_DATA_HOME/Trash`, falling back to `$HOME/.local/share/Trash`. To set an alternative trash directory, use the `-T,--trash-dir` command-line option.

Since this trash system follows the Freedesktop specification, it is able to handle files trashed by different Trash implementations.

For a more detailed explanation see the [Trashing files](https://github.com/leo-arch/clifm/wiki/Common-Operations#trashing-files) section.

---

#### **tag**

Arguments: **[add, del, list, list-full, new, merge, purge, rename, untag] [FILE]... [[:]TAG]**

`tag` is the main `Etiqueta` command, **clifm**'s built-in files tagging system. For a complete desciption of this command see the [Tagging files](https://github.com/leo-arch/clifm/wiki/Common-Operations#tagging-files) section.

---

#### **te**

Arguments: **FILE ...**

Toggle executable bit (on user, group, and others) on _FILE(s)_. It is equivalent to the -x and +x options for the shell **chmod**(1) command.

---

#### **tips**

Print the list of **clifm** tips

---

#### **u, untrash**

Arguments: **[*, a, all] [FILE ...]

If filenames are passed as parameters (usually via tab completion), restore them to their original location. Otherwise, this function prints a list of currently trashed files allowing the user to choose one or more of these files to be untrashed. You can also untrash all trashed files at once using the `*`, `a` or `all` parameter, for example: `u *`.

---

#### **unpin**

This command takes no argument. It just frees the current pin and, if it exists, deletes the `.pin` file generated by the [pin command](https://github.com/leo-arch/clifm/wiki/Introduction#pin).

---

#### **vv**

Arguments: **FILE... DIR**

Copy _FILE(s)_ to _DIR_ and bulk rename then at once. Examples:

Copy all selected files to `mydir` and rename them:

```sh
vv sel mydir
```
Copy all PDF files to `mydir` and rename them:
```sh
vv *.pdf mydir
```

---

#### **ver, version**

Show **clifm** version details.

---

#### **view**

Arguments: **[FILE... | edit [APP] | purge]**

Preview files in full-screen mode (**fzf**(1) is required). <kbd>Alt+-</kbd> is also available (current directory only).

Whith no arguments, the current directory is assumed. Otherwise, only specified files are previewed: e.g., `view *.png` or `view sel`.

Since version 1.8.1, this command allows file selection. Mark files with <kbd>TAB</kbd> and then press <kbd>Enter</kbd> or <kbd>Right</kbd> to confirm: marked files will be automatically sent to the Selection box.

Run `view purge` to purge the thumbnails directory (`$XDG_CACHE_HOME/clifm/thumbnails`) of dangling thumbnails (since 1.22.12).<sup>1</sup>

To edit the previewer configuration file, enter `view edit`, or `view edit vi` to open it with a specific application, in this case **vi**(1).

The [`clifimg` plugin](https://github.com/leo-arch/clifm/tree/master/misc/tools/imgprev#image-previews-via-ueberzug) can be used to make `view` display images as well.

For more information see the [shotgun section](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun).

<sup>1</sup> Make sure you're running an up to date version of the [`clifmimg` script](https://github.com/leo-arch/clifm/blob/master/misc/tools/imgprev/clifmimg): if not, copy the current version to `$XDG_CONFIG_HOME/clifm`. This script is responsible of generating image thumbnails and keeping the thumbnails database (`$XDG_CACHE_HOME/clifm/thumbnails/thumbnails.info`) up to date.

---

#### **ws**

Arguments: **[NUM/NAME, +, -]**

**Clifm** offers up to eight workspaces, each with its own independent path.

With no argument, the `ws` command prints the list of workspaces (names, if defined) and its corresponding paths, highlighting the current workspace. Use `NUM` to switch to workspace _NUM_, _NAME_ to swith to the workspace named _NAME_, the plus sign (`+`) to switch to the next workspace, and the minus sign (`-`) to switch to the previous workspace. Four keyboard shortcuts are available to easily switch to any  workspace: <kbd>Alt+[1-8]</kbd>.

Every time an empty workspace is created, it starts in the path to the workspace from which it was invoked (in other words, in the current working directory).

Though workspaces are unnamed by default, you can name your workspaces wathever you like using the `WorkspaceNames` option in the configuration file.

---

#### **x, X**

Arguments: **[DIR]**

Open _DIR_, or the current working directory if _DIR_ is not specified, in a new instance of **clifm**, as root if `X` (uppercase), as unprivileged user if `x` (lowercase). `TerminalCmd` (see the [configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file) will be used to launch the new instance. If it is not set, `xterm` will be used as fallback terminal emulator.

This function is only available for graphical environments.

---

## Keybindings

**NOTE**: Bear in mind that the following are the default keybindings, but may be freely modified by the user. Consult the [keybindings customization page](https://github.com/leo-arch/clifm/wiki/Customization#keybindings).

| Keyboard shortcut | Action | Name <sup>1</sup> |
| --- | --- | --- |
| <kbd>Ctrl+a</kbd>, <kbd>Home</kbd> | Move the cursor to the beginning of the line | |
| <kbd>Ctrl+e</kbd>, <kbd>End</kbd> | Move the cursor to the end of the line | |
| <kbd>Ctrl+Alt+j</kbd> | Toggle the vi editing mode |
| <kbd>Ctrl+f</kbd> | Move the cursor one character right, or accept the given suggestion if available | |
| <kbd>Ctrl+b</kbd> | Move the cursor one character left | |
| <kbd>Ctrl+k</kbd> | Delete line starting form current cursor position | |
| <kbd>Alt+c</kbd>, <kbd>Ctrl+u</kbd>, <kbd>Ctrl+c</kbd> | Delete the entire line | `clear-line` |
| <kbd>Alt+q</kbd> | Delete the last word<sup>2</sup> | |
| <kbd>Ctrl+y</kbd> | Copy the line buffer to the clipboard<sup>3</sup> | |
| <kbd>Up</kbd>, <kbd>Ctrl+p</kbd> | Move to the previous entry in the commands history | |
| <kbd>Down</kbd>, <kbd>Ctrl+n</kbd> | Move to the next entry in the commands history | |
| <kbd>Right</kbd>, <kbd>Ctrl+f</kbd> | Accept the entire suggestion | `accept-suggestion` |
| <kbd>Alt+Right</kbd>, <kbd>Alt+f</kbd> | Accept the first suggested word only | `accept-suggested-word` |
| <kbd>Alt+n</kbd> | Create new file or directory | `create-file` |
| <kbd>Alt+g</kbd> | Toggle group-dirs | `group-dirs` |
| <kbd>Alt+,</kbd> | Toggle list-only-directories | `only-dirs` |
| <kbd>Alt+l</kbd> | Toggle long-view-mode | `toggle-long` |
| <kbd>Alt+i</kbd>, <kbd>Alt+.</kbd> | Toggle hidden files | `toggle-hidden` |
| <kbd>Alt++</kbd> | Toggle follow-links (long view only) | `toggle-follow-links-long` |
| <kbd>Ctrl+Alt+l</kbd> | Toggle max-filename-length | `toggle-max-name-len` |
| <kbd>Ctrl+Alt+i</kbd>, <kbd>Alt+Tab</kbd> | Toggle disk usage analyzer mode | `toggle-disk-usage` |
| <kbd>Alt+w</kbd> | Toggle full-path-filenames (virtual directories) | `toggle-virtualdir-full-paths` |
| <kbd>Ctrl+l</kbd> | Refresh the screen (reprint files in current directory and update prompt) | `refresh-screen` |
| <kbd>Alt+o</kbd> | Lock terminal | `lock` |
| <kbd>Alt+t</kbd> | Clear program messages | `clear-msgs` |
| <kbd>Alt+m</kbd> | List mountpoints | `mountpoints` |
| <kbd>Alt+b</kbd> | Launch the Bookmark Manager | `bookmarks` |
| <kbd>Alt+h</kbd> | Show directory history | `show-dirhist` |
| <kbd>Alt+s</kbd> | Open the Selection Box | `selbox` |
| <kbd>Alt+-</kbd> | Preview files in the current directory (`view` command) | `launch-view` |
| <kbd>Alt+a</kbd> | Select all files in the current directory | `select-all` |
| <kbd>Alt+d</kbd> | Deselect all files | `deselect-all` |
| <kbd>Alt+0</kbd> | Run MAS, the files pager, on the current directory | `run-pager` |
| <kbd>Alt+p</kbd> | Change to the pinned directory | `pinned-dir` |
| <kbd>Alt+[1-8]</kbd> | Switch to workspace 1-8 | `workspace[1-8]` |
| <kbd>Alt+r</kbd> | Change to the root directory | `root-dir` |
| <kbd>Alt+e</kbd>, <kbd>Home</kbd> | Change to the home directory | `home-dir` |
| <kbd>Alt+u</kbd>, <kbd>Shift+Up</kbd> | Change to the parent directory | `parent-dir` |
| <kbd>Alt+j</kbd>, <kbd>Shift+Left</kbd> | Change to the previous visited directory | `previous-dir` |
| <kbd>Alt+k</kbd>, <kbd>Shift+Right</kbd> | Change to the next visited directory | `next-dir` |
| <kbd>Ctrl+Alt+o</kbd> | Switch to the previous profile | `previous-profile` |
| <kbd>Ctrl+Alt+p</kbd> | Switch to the next profile | `next-profile` |
| <kbd>Ctrl+Alt+a</kbd> | Archive selected files | `archive-sel` |
| <kbd>Ctrl+Alt+e</kbd> | Export selected files | `export-sel` |
| <kbd>Ctrl+Alt+r</kbd> | Rename selected files | `rename-sel` |
| <kbd>Ctrl+Alt+d</kbd> | Remove selected files | `remove-sel` |
| <kbd>Ctrl+Alt+t</kbd> | Trash selected files | `trash-sel` |
| <kbd>Ctrl+Alt+v</kbd> | Copy selected files to the current directory | `paste-sel` (since 1.23.11 also `copy-sel`) |
| <kbd>Alt+y</kbd> | Toggle light-mode | `toggle-light` |
| <kbd>Alt+z</kbd> | Switch to previous sort method | `sort-previous` |
| <kbd>Alt+x</kbd> | Switch to next sort method | `sort-next` |
| <kbd>Ctrl+Alt+x</kbd> | Launch new instance of **clifm** | `new-instance` |
| <kbd>Alt+v</kbd> | Prepend `CLIFM_SUDO_CMD` (typically `sudo` or `doas`) to the current command line | `prepend-sudo` |
| <kbd>F1</kbd> | Go to the manpage | `show-manpage` |
| <kbd>F2</kbd> | List commands | `show-cmds` |
| <kbd>F3</kbd> | List keybindings | `show-kbinds` |
| <kbd>F6</kbd> | Open the MIME list file | `open-mime` |
| <kbd>F7</kbd> | Open the shotgun configuration file | `open-preview` |
| <kbd>F8</kbd> | Open the current color scheme file | `edit-color-scheme` |
| <kbd>F9</kbd> | Open the keybindings file | `open-keybinds` |
| <kbd>F10</kbd> | Open the main configuration file | `open-config` |
| <kbd>F11</kbd> | Open the bookmarks file | `open-bookmarks` |
| <kbd>F12</kbd> | Quit | `quit` |
| _unset_ | Restore all trashed files | `untrash-all` |
| _unset_ | Open/change-to the last selected file/directory | `open-sel` |
| _unset_ | Move selected files to the current directory | `move-sel` |
| _unset_ | Open the jump database file | `open-jump-db` |
| _unset_ | Display the commands history list (same as `!<TAB>`) | `cmd-hist` |

<sup>1</sup> This column refers to the name of the function in the [keybindings file](https://github.com/leo-arch/clifm/blob/master/misc/keybindings.clifm). These names are used for [keybindings customization](https://github.com/leo-arch/clifm/wiki/Customization#keybindings). An empty value means that the keybinding for this particular function is not customizable \
<sup>2</sup> Besides space, the following characters are taken as word delimiters: `/.-_=,:;@+*&$#<>%~|({[]})¿?¡!` \
<sup>3</sup> Bound to the [xclip.sh](https://github.com/leo-arch/clifm/blob/master/plugins/xclip.sh) plugin.

### Keybindings issues

Some of the above keybindings might not work on your console/terminal emulator, depending on the console/terminal, window manager and/or operating system settings. Some example cases and their workarounds:

#### 1) Default keybindings will just not work:

* _Haiku terminal_: Most of these keybindings will not work on the Haiku terminal, since <kbd>Alt</kbd> plays here the role <kbd>Ctrl</kbd> usually plays in most other systems (see the [Haiku documentation](https://www.haiku-os.org/docs/userguide/en/keyboard-shortcuts.html)). To fix this [set your custom keybindings](https://github.com/leo-arch/clifm/wiki/Customization#keybindings).

* _Kernel built-in console_: Key sequences involving <kbd>Shift</kbd> (<kbd>Shift+Up</kbd>, <kbd>Shift+Left</kbd>, and <kbd>Shift+Right</kbd> in our case) will just not work. You can either bind the corresponding functions to another keybinding or use the alternative key sequences instead: <kbd>Alt+u</kbd>, <kbd>Alt+j</kbd>, and <kbd>Alt+k</kbd> respectively

#### 2) Keybindings are not bound/recognized by the console/terminal emulator:

**a)** _Tmux_ / _Screen_: If running **clifm** on Tmux/Screen, and Tmux/Screen is running on top of an Xterm, keybindings will not work. To fix this make sure to set the following resource in your `.Xresources` file and then restart Xterm:

```
echo "XTerm*metaSendsEscape: true" >> ~/.Xresources
xrdb merge ~/.Xresources
```

**b)** _FreeBSD_ (_sc_), _DragonFly_ (_cons25_), _NetBSD (wsvt25), and OpenBSD (vt220) kernel consoles_: Key sequences involving <kbd>Alt</kbd> will not work out of the box. Here's how to make it work:

* On _FreeBSD_ / _DragonFly_:
You need to create a customized keymap based on your current keymap (here I use `us` as example). First, copy `/usr/share/syscons/keymaps/us.iso.kbd` to `/usr/share/syscons/keymaps/us.clifm.kbd`. Next, edit `us.clifm.kbd` and replace all instances of `lalt` with `meta` (if you want the Right Alt key as well, do the same for `ralt`). Next, remap the `Alt key` to the `Windows key`, whose scancode is, in my case, `105` (to find the scancode for a given key, you can use the `misc/kbdscan` port):

```
105   lalt   lalt   lalt   lalt   lalt   lalt   lalt   lalt    0
```

Finally, add this line to `/etc/rc.conf`:

```sh
keymap="us.clifm.kbd"
```
**Note**: For more information about this issue, consult [this article](https://www.emacswiki.org/emacs/MetaKeyProblems) from the `EmacsWiki` \
**Note 2**: **Clifm** provides a copy of [us.clifm.kbd](https://github.com/leo-arch/clifm/blob/master/misc/freebsd/us.clifm.kbd). For other keymaps, you need to manually create the keymap file as described here. \
**Note 3**: If you prefer not to go through all this hassle, you can use <kbd>Esc</kbd> instead of <kbd>Alt</kbd>, for example, <kbd>Esc+.</kbd> instead of <kbd>Alt+.</kbd> to toggle hidden files on/off.

* On _OpenBSD_:
1) Copy `/etc/examples/wsconsctl.conf` to `/etc` (if it does not already exist)
2) Add the `metaesc` flag to your current keyboard enconding. For example `keyboard.encoding=us.metaesc`
You might need to reboot the machine for changes to take effect.

* On _NetBSD_:
Add the `metaesc` flag to your current encoding in `/etc/wscons.conf`. Example: `encoding us.metaesc`
You might need to reboot the machine for changes to take effect.

**c)** _Konsole_ terminal emulator: If <kbd>Shift+Left</kbd> and <kbd>Shift+Right</kbd> are not already bound to any function, you need to bind them manually. Go to `Settings -> Edit current profile -> Keyboard -> Default (Xfree4)`, and add these values:
```sh
Left+Shift	\E[1;2D
Right+Shift	\E[1;2C
```
If they are already bound, by contrast, you only need to unbound them (go to `Settings -> Configure keyboard shortcuts`, click on the corresponding keybinding, and set it to `Custom (none)`).

**d)** _Mlterm_: Alt keybindings key do not work by default. To fix this, copy `/etc/mlterm/main` to `~/.mlterm/main` and set the following settings:
```sh
mod_meta_key = alt
mod_meta_mode = esc
```

#### 3) Keybindings are already used by another application:

* On some terminal emulators, some keybindings might be already bound to specific terminal functions, so that you only need to unbind them or rebind the corresponding functions to different key sequences.

* Window managers: In case some of these keybindings are already used by your window manager, you only need to unbind the key or rebind the corresponding function to another key (either in your window manager on in **clifm** itself). Since each window manager uses its own mechanisms to set/unset keybindings, you should consult the appropriate manual.

### Summarizing

Keybindings might not work for several reasons:

| Cause | Solution/workaround
| --- | --- |
| The keybinding is hard-coded (or it isn't convenient to modify) in another application, either the operating system itself (Haiku case), or the terminal/console (kernel console case) | Bind **clifm**'s corresponding function to some other key/key-sequence or use some of the provided alternative key sequences |
| The keybinding is not bound/recognized by the console/terminal emulator itself | Bound the keybinding from the console/terminal emulator settings |
| The keybinding is already taken by other application (Window Manager or console/terminal emulator) | Rebind the corresponding key from the application or change **clifm**'s keybinding for that function |

### Next: [Advanced tricks](https://github.com/leo-arch/clifm/wiki/Advanced)
