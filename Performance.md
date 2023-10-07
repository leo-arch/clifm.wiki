# Table of contents

- [Statistics](#1-statistics)
  - [Memory usage](#a-memory-usage)
  - [Disk usage](#b-disk-usage)
    - [Binary size](#b1-binary-size)
    - [Package size](#b2-package-size)
 - [Performance](#c-performance)
    - [System calls](#c1-syscalls-listing-4079-files)
    - [Listing time](#c2-listing-time-clifm-vs-ls-listing-100000-files)
- [Optimization](#2-optimization)
  - [Getting some extra performance](#getting-some-extra-performance)
  - [CliFM and terminal emulators](#clifm-and-terminal-emulators)

# 1) Statistics

All the following tests were executed on exactly the same system using **clifm** 1.14.

## a) Memory usage

Data retrieved via `htop`

| Application | Resident (3,549 files) | Resident (100,000 files) |
| --- | --- | --- |
| ranger | 43384k | 542M |
| rnr | 71828k | --fails-- |
| lf | 22608k | 103M |
| xplr | 13484k | 149M |
| yazi | 14504K | 45M |
| mc | 12204k | 35M |
| broot | 11960k | --fails-- |
| vifm | 9816k | 101M |
| clex | 7368k | 78M |
| joshuto | 7512k | 38M |
| fff | 6366k | 79M |
| **clifm** | **6252k** | **24M** |
| nnn | 4040k | 10M |
| cfiles | 3796k | --fails-- |

## b) Disk usage

Data retrieved via: `du`

### b.1) Binary size

| Binary | Size |
| --- | --- |
| /usr/bin/broot | 10316k |
| /usr/bin/yazi | 8176K |
| /usr/bin/xplr | 5044k |
| /usr/bin/joshuto | 4420k |
| /usr/bin/lf | 3864k |
| /usr/bin/vifm | 1560k |
| /usr/bin/mc | 1260k |
| **/usr/bin/clifm** | **1044k**<sup>1</sup> |
| /usr/bin/pilot | 736k |
| /usr/bin/clex | 420k |
| /usr/bin/nnn | 120k |
| /usr/bin/cfiles | 44k |

<sup>1</sup> If compressed via `upx(1)` we get a much smaller binary size: 404k.

### b.2) Package size

Data retrieved via `pacman -Qi`

| Package | Installed size | 
| --- | --- |
| broot | 10.71 MiB |
| yazi | 7.99 MiB |
| mc | 7.03 MiB |
| joshuto | 4.68MiB |
| lf | 4.30 MiB |
| xplr | 5.21MiB |
| vifm | 2.84 MiB |
| ranger | 2.64 MiB |
| **clifm** | **1.30 MiB** |
| clex | 439.20 KiB |
| rnr | 633.29 KiB |
| nnn | 346.41 KiB |
| cfiles | 45.43 KiB |
| fff | 45.39 KiB |

## c) Performance

### c.1) SysCalls (listing 3,549 files)

Data retrieved using `strace -c`

| Application | Syscalls |
| --- | --- |
| cfiles | 113,079 |
| joshuto | 90,592 |
| lsd | 65,607 |
| xplr | 30,955 |
| rnr | 15,782 |
| **clifm** | **13,397**<sup>1</sup> |
| fff | 11,895 |
| ranger | 10,461 |
| mc | 9,194 |
| clex | 8,403 |
| exa | 5,645 |
| broot | 5,088 |
| nnn | 3,786 |
| **clifm (light)** | **1,508** |
| ls | 964 |
| lf | 322 |

<sup>1</sup> On Linux, **clifm** checks for files capabilities using [**cap_get_file**(3)](https://www.man7.org/linux/man-pages/man3/cap_get_file.3.html), which performs 2 system calls per file: **capget**(2) and **getxattr**(2), considerably increasing thus the amount of system calls. In case you don't need to know about capabilities, run with `--no-file-cap` (in which case the amount of system calls drops to 9,321). Also, **clifm** loads executable binaries in PATH for the completion system, which needs more than 3,000 system calls (depending on the amount of binaries found). If we skip this step (via the `-x` flag) we get a grand total of 5,911 system calls. 

### c.2) Listing time: **clifm** vs **ls**(1) (listing 100,000 files)

Note that the **clifm** commands below attempt to replicate the corresponding `ls` output, focusing only on listing speed (which is why we disable some **clifm**-specific features: config files (`-S`), external commands (`-x`), ELN's (`-e`), file capabilities and extension checks (`--no-file-cap`, `--no-file-ext`), and names trimming (`--no-trim-names`)).

These tests have been performed using **time**(1) with the `-p` option.

#### a. Normal mode

`clifm -Sxe --list-and-quit --no-file-cap --no-file-ext --no-trim-names`:

```
real 0.94
user 0.26
sys 0.31
```
`ls --color=always`:

```
real 0.93
user 0.36
sys 0.34
```
#### b. Long/detail mode

`clifm -LSxe --list-and-quit --no-file-cap --no-file-ext --no-trim-names --no-color`:

```
real 1.98
user 0.73
sys 0.75
```
`ls -l`:

```
real 2.02
user 0.67
sys 0.83
```

---

As you can see, **clifm** performs quite well on each of the testing fields, positioning itself overall among the two or three most performant terminal file managers for Unix systems.

# 2) Optimization

## Getting some extra performance

As you can see, **clifm** is by itself quite fast by default. But if speed is still an issue, it is possible to get some extra performance:

**1. Disable the files counter**, used to print the amount of files contained by listed directories. Disabling this option produces a nice performance boost._<sup>1</sup>_

**2. Disable some features**: icons (if enabled), columns, sorted files, directories first, files capabilities check, files extension check, symlinks resolution, Unicode, colors, and, if already running without colors, file type indicators (classification):

```sh
clifm --no-colors --no-columns --no-classify --no-files-counter --no-unicode --no-dirs-first --sort=0 --no-file-cap --no-file-ext --no-follow-symlink
```

**3. Run in [light mode](https://github.com/leo-arch/clifm/wiki/Specifics#light-mode)**

**4. Limit listed files**. Because listing lots of files could be expensive and time consuming, you can also try to limit the amount of files printed for each visited directory (see the [`mf` command](https://github.com/leo-arch/clifm/wiki/Introduction#mf)).

**5. Run in [stealth mode](https://github.com/leo-arch/clifm/wiki/Specifics#stealth-mode)**

**6. Compile in/out a few features**:

    a) Compile with `-D_TOURBIN_QSORT` to use Alexey Tourbin faster qsort implementation instead of **qsort(3)**. \
    b) Compile out features you don't need to get a bit smaller, and thereby faster, executable. For example, to compile out icons and translation support:
```sh
clang ... -D_TOURBIN_QSORT -D_NO_GETTEXT -D_NO_ICONS ...
```

For more information consult the [compiling features in/out](https://github.com/leo-arch/clifm/blob/master/src/README.md#compiling-features-inout) section.

<sup>1</sup> Disable the files counter either via the `--no-files-counter` command line option, the `FilesCounter` option in the configuration file or the [`fc` command](https://github.com/leo-arch/clifm/wiki/Introduction#fc).

## Clifm and terminal emulators

Despite the above, however, it is important to bear in mind that listing speed does not only depend on the program's code and enabled features, but also on the terminal's rendering speed.<sup>1</sup> Old, basic terminal emulators like `Xterm`, `Aterm`, and the `kernel built-in console` are quite slow compared to more modern ones like `Urxvt`, `Lxterminal`, `ST`, or `Alacritty`, to name just a few.<sup>2</sup>

<sup>1</sup> On this topic, see [this excellent article](https://anarc.at/blog/2018-05-04-terminal-emulators-2/) written by Anarcat. See also https://stackoverflow.com/questions/3857052/why-is-printing-to-stdout-so-slow-can-it-be-sped-up.

<sup>2</sup> If using `Xterm`, setting the `fastScroll` resource to `true` in your `~/.Xresources` file produces a quite decent performance boost in terms of rendering speed: `XTerm*fastScroll: true`. Even thus, nonetheless, it is far behind modern terminal emulators, specially when it comes to large directories.
