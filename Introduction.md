# Introduction

## What is CliFM?

CliFM is, as its very name suggests, a **Command Line Interface File Manager for the Unix terminal**. And it is it in the strictest sense of the word. Indeed, whenever we think of terminal file managers (FM's), we almost immediately think of curses-based FM's; and the reason is quite simple: because *in fact*, almost all, if not all, terminal FM's happen to be curses-based. But this does not imply at all that they are actually the same thing; terminal FM's need not to be curses-based. And CliFM is the living proof of this: a non-curses terminal FM that, as such, never hides the command line, but works along with it extending the shell capabilities: bookmarks, files selection, files previews, bulk rename, directory jumper, profiles, resource opener, git integration, plugins, and more.

Briefly put, CliFM is a full-featured, non-curses terminal FM. And insofar as it is written in C with performance in mind, it is really fast and lightweight.

## Should I try CliFM?

The answer is quite straightforward: it all depends on what you need.

However, there are a couple of points that deserve consideration:

1) Since CliFM does not rely on curses, it does not hide the shell: it is always there just as if you were in your terminal, typing commands as usual. You can type shell commands along with CliFM internal commands, for both are just "typing commands".

2) Nonetheless, no feature is lost: whatever can be done in any other file manager can be done in CliFM as well. The plugins system indeed is designed with this purpose in mind: to easily extend (even with simple shell scripts) CliFM functionalities.

Even if you really miss curses, the `fzfnav` plugin (binded by default to the '-' actions (just press '-' and then <kbd>Enter</kbd>); <kbd>Alt+-</kbd>, works as well), allows you to navigate the filesystem via `FZF` (including `file previews` implemented via `Ueberzug`), and thereby using a curses interface. Not even curses is lost!

Users really used to the command line will feel really comfortable with a non-curses FM, for the simple reason that it just sticks to the command line. In fact, the amazing power of Unix comes, not from the GUI, neither from the TUI, but from the CLI, from the command line interface. This is why we strongly believe that Unix lovers, just like us, will really appreciate a non-GUI, non-curses, shell-like or truly command line interface file manager. This is our motto: Stick to the CLI.

## Main design and goals

### Design decisions

The main key to CLiFM's design is, as you can guess, **the rejection of the curses interface**. Do we reject curses because it is bad? NOT AT ALL. Curses is in fact an amazing library, and curses FM's are just great. We decided to leave curses aside mainly because a non-curses FM should exist. After all, Unix and FLOSS software are the land of freedom, and freedom imply choices, and choices imply alternatives.

So, without curses, the question is: How do we access files? The obvious answer is: "Like in the shell, via filenames". But there's still another option: numbers, that is to say, numbers corresponding to each listed filename: it is easier to type just "1" than an entire filename. This is what we call ELN, namely, "Entry List Number". And thereby, the curses interface was replaced by **a fully command line interface using both filenames and ELN's**.

In a purely command line environment we can only type commands; and that's what we did. But in order to make our commands easy and fast we needed to implement really **short commands**, ideally one character long (most of them supporting also a long alternative).

But typing could be cumbersome and tricky sometimes, specially when it comes to long filenames or paths. The same goes for numbers, or ELN's: is this number really the number of the file I want? To address this issue, and because this is the traditional command line way, we build a **completion/expansion system** based on **readline**(3). The TAB key is the command line best friend. And do not think we didn't try alternatives to readline. But for better or worse it is the most complete line editing library out there.

### Goals

[Keep it short and simple](https://en.wikipedia.org/wiki/KISS_principle); do whatever needs to be done in the easiest and shortest way. Overengineery is not allowed. CliFM want's **simplicity**.

**Speed and performance**: Indeed, we devoted much of our programming abilities to ensure the best possible performance. We wanted a really fast and lightweight file manager. Speed and performance is perhaps the main consequence of simplicity.

**Power, features, and extensibility**: A file manager that can perform only basic file operations is just half file manager. If not a file manager, what is supposed to perform the remaining, non-basic file operations? CliFM is intended to be thus a full-featured file manager. However, this imposed us a challenge: how to remain fast and simple and, at the same time, provide advanced features? Some of these features (like the jump function) are built into the source code, and others are implemented externally, so to say, via a simple plugins system, in order not to over complicate and overload what should remain as simple as possible. This plugins system is what makes CliFM a flexible and extensible file manager.

**Customization**: Customization is not really a need, or at least, not a program's need. It is however more like a good and friendly gesture towards the user. The ability of making the program fit my needs and preferences, to adapt it to my own system and environment, the ability to play and tinker with the program, is something that, for very good reasons, users really appreciate. The more a program is "mine", the less alien it is for me. And after all, every piece of (free) software is (or at least should be) devoted to the users.

**Portability**: Portability is also important to us, but for the time being we have devoted much more attention to performance than to portability. Nonetheless, CLiFM is working fine not only on Linux, of course, but also on FreeBSD, and not only on X86_64 architectures, but on i386 and ARM machines as well.

Needles to say, to build a friendly, collaborative community around CliFM is one of our main aims.

## Installation

### Dependencies:

`glibc` and `coreutils`, of course, but also `libcap`, `acl`, `file`, and `readline`. For Archlinux users, all these dependenciess are part of the `core` repository. In Debian systems two packages must be installed before compilation: `libcap-dev` and `libreadline-dev`. In Fedora based systems you need `libcap-devel` and `readline-devel`.

Optional dependencies: `sshfs`, `curlftpfs`, and `cifs-utils` (for remote filesystems support); `atool`, `archivemount`, `genisoimage`, `p7zip`, and `cdrtools` (for archiving and compression support), and `icons-in-terminal` to enable the icons feature.

### Compiling and Running CliFM:

#### Arch Linux

You'll find the corresponding packages on the AUR: the [stable](https://aur.archlinux.org/packages/clifm) and the [development](https://aur.archlinux.org/packages/clifm-git) version. 

Of course, you can also clone, build, and install the package using the PKGBUILD file:

```
$ git clone https://github.com/leo-arch/clifm.git
$ cd clifm
$ makepkg -si
```

#### Debian-based
**NEW**: A .deb package (for x86_64) is now available in [Releases](https://github.com/leo-arch/clifm/releases).

#### Other Linux distributions (or FreeBSD):

1. Clone the repository

```
$ git clone https://github.com/leo-arch/clifm.git
$ cd clifm
```

2. Run `make` as follows:

```
$ sudo make install
```


## Getting help

There are several ways of getting help in CliFM. Once in the program, enter `?` to see a minimal list of options, commands, and keybindings,
or press <kbd>F1</kbd> to access the manpage (you will find the full description/help here), <kbd>F2</kbd> to go to the COMMANDS section of th manpage, or <kbd>F3</kbd> to go to the KEYBOARD SHORTCUTS section. A convenient way of getting full information about CliFM commands is via the `ih` action, binded by default to the interactive help plugin (`ihelp.sh`). Just type `ih` to run the plugin (it depends on `FZF`) and select the command you want to obtain information about it.


## Interface

![interface](https://github.com/leo-arch/clifm/blob/master/images/interface.png)
