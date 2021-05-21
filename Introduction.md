# Introduction

## What is CliFM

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
