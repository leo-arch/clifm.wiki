# Introduction

## What is CliFM

CliFM is, as its very name suggests, a **Command Line Interface File Manager for the Unix terminal**. And it is it in the strictest sense of the word. Indeed, whenever we think of terminal file managers (FM's), we almost immediately think of curses-based FM's; and the reason is quite simple: because *in fact*, almost all, if not all, terminal FM's happen to be curses-based. But this does not imply at all that they are actually the same thing; terminal FM's need not to be curses-based. And CliFM is the living proof of this: a non-curses terminal FM that, as such, never hides the command line, but works along with it extending the shell capabilities: bookmarks, files selection, files previews, bulk rename, directory jumper, profiles, resource opener, git integration, plugins, and more.

Briefly put, CliFM is a full-featured, non-curses terminal FM. And insofar as it is written in C with performance in mind, it is really fast and lightweight.

## Should I try CliFM

## Main design and goals

## Installation

### Dependencies:

`glibc` and `coreutils`, of course, but also `libcap`, `acl`, `file`, and `readline`. For Archlinux users, all these dependenciess are part of the `core` reposiroty. In Debian systems two packages must be installed before compilation: `libcap-dev` and `libreadline-dev`. In Fedora based systems you need `libcap-devel` and `readline-devel`.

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

## Interface
