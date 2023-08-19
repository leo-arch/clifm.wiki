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

All the following tests were executed on exactly the same system (Xterm, Openbox, Arch Linux, Intel 2 cores 2400 Mhz, 4Gb, SSD).

## a) Memory usage

Data retrieved via `htop`

| Application | Resident (3,549 files) | Resident (100,000 files) |
| --- | --- | --- |
| ranger | 43384k | 542M |
| rnr | 71828k | _fails_ |
| lf | 22608k | 103M |
| xplr | 13484k | 149M |
| mc | 12204k | 35M |
| broot | 11960k | _fails_ |
| vifm | 9816k | 101M |
| clex | 7368k | 78M |
| joshuto | 7512k | 38M |
| fff | 6366k | 79M |
| **clifm** | **6252k** | **24M** |
| nnn | 4040k | 10M |
| cfiles | 3796k | _fails_ |

## b) Disk usage

Data retrieved via: `du`

### b.1) Binary size

| Binary | Size (kB) |
| --- | --- |
| /usr/bin/broot | 10316 |
| /usr/bin/xplr | 5044 |
| /usr/bin/joshuto | 4420 |
| /usr/bin/lf | 3864 |
| /usr/bin/vifm | 1560 |
| /usr/bin/mc | 1260 |
| **/usr/bin/clifm** | **1044**<sup>1</sup> |
| /usr/bin/pilot | 736 |
| /usr/bin/clex | 420 |
| /usr/bin/show | 136 |
| /usr/bin/nnn | 120 |
| /usr/bin/cfiles | 44 |

<sup>1</sup> If compressed via `upx(1)` we get a much smaller binary size: 404k.

### b.2) Package size

Data retrieved via `pacman -Qi`

| Package | Installed size | 
| --- | --- |
| broot | 10.71 MiB |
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
| cfiles | 113079 |
| joshuto | 90592 |
| lsd | 65607 |
| xplr | 30955 |
| **clifm** | **17646** |
| mc | 16207 |
| rnr | 15782 |
| fff | 11895 |
| ranger | 10461 |
| clex | 10404 |
| exa | 5645 |
| broot | 5088 |
| nnn | 3786 |
| **clifm (light)** | **1508** |
| ls | 964 |
| lf | 322 |

### c.2) Listing time: CliFM vs ls (listing 100000 files)

These tests have been made using three different benchmarking applications.

Note: We have benchmarked two modern ls replacements as well (lsd and exa), and both resulted to be 20 or more times(!) slower than ls and CliFM. 

#### a) **time** (Bash built-in)

| Application | Time (normal mode) | Time (detail mode) |
| --- | --- | --- |
| **clifm** | **real  0m1.244s** | **real  0m2.657s** |
| ls | real  0m0.785s | -- fails-- |
| **clifm (light)** | **real 0m0.648s** | **real  0m2.311s** |

#### b) **time(1)**

**`/usr/bin/clifm --list-and-quit --no-eln --no-files-counter --no-dirs-first --no-classify --no-colors`:**
```sh
0.33user 0.55system 0:01.13elapsed 78%CPU (0avgtext+0avgdata 42576maxresident)k
0inputs+16outputs (0major+16782minor)pagefaults 0swaps
```

**`/usr/bin/ls -A`:**
```sh
0.32user 0.14system 0:00.71elapsed 66%CPU (0avgtext+0avgdata 25900maxresident)k
0inputs+0outputs (0major+6055minor)pagefaults 0swaps
```

**`/usr/bin/clifm --list-and-quit --no-eln --no-files-counter --no-dirs-first --no-classify --no-colors --light-mode`:**
```sh
0.18user 0.18system 0:00.63elapsed 59%CPU (0avgtext+0avgdata 44496maxresident)k
0inputs+16outputs (0major+17263minor)pagefaults 0swaps
```

#### c) **[hyperfine](https://github.com/sharkdp/hyperfine)**

**c.1) ls vs CliFM (normal mode)**:
```sh
Benchmark #1: /bin/ls -A ~/Documents/test/test2/testdir/
  Time (mean ± σ):     285.6 ms ±   4.3 ms    [User: 223.7 ms, System: 60.5 ms]
  Range (min … max):   281.7 ms … 297.1 ms    10 runs
 
Benchmark #2: ./clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-dirs-first ~/Documents/test/test2/testdir/
  Time (mean ± σ):     753.8 ms ±  10.4 ms    [User: 287.0 ms, System: 464.8 ms]
  Range (min … max):   740.0 ms … 771.0 ms    10 runs
 
Summary
  '/bin/ls -A ~/Documents/test/test2/testdir/' ran
    2.64 ± 0.05 times faster than './clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-dirs-first ~/Documents/test/test2/testdir/'
```

**c.2) ls vs CliFM (light mode)**:
```sh
hyperfine '/bin/ls -A ~/Documents/test/test2/testdir/' './clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-dirs-first --light-mode ~/Documents/test/test2/testdir/'
Benchmark #1: /bin/ls -A ~/Documents/test/test2/testdir/
  Time (mean ± σ):     285.1 ms ±   3.4 ms    [User: 222.4 ms, System: 62.0 ms]
  Range (min … max):   282.1 ms … 292.1 ms    10 runs
 
Benchmark #2: ./clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-dirs-first --light-mode ~/Documents/test/test2/testdir/
  Time (mean ± σ):     244.9 ms ±   0.5 ms    [User: 169.0 ms, System: 75.1 ms]
  Range (min … max):   244.0 ms … 245.9 ms    12 runs
 
Summary
  './clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-dirs-first --light-mode ~/Documents/test/test2/testdir/' ran
    1.16 ± 0.01 times faster than '/bin/ls -A ~/Documents/test/test2/testdir/'
```

---
As you can see, _**clifm** performs quite well in each of the testing fields, positioning itself among the two or three most performant terminal file managers for Unix systems.

However, **even if it would have resulted last, the worst in each field of comparison, it would still beat all the remaining applications hands down in one single, but crucial respect: **clifm** is the only true, 100% Command Line Interface File Manager**.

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

## _CliFM_ and terminal emulators

Despite the above, however, it is important to bear in mind that listing speed does not only depend on the program's code and enabled features, but also on the terminal emulator used.<sup>1</sup> Old, basic terminal emulators like `Xterm`, `Aterm`, and the `kernel built-in console` are really slow compared to more modern ones like `Urxvt`, `Lxterminal`, `ST`, and `Terminator`, to name just a few.<sup>2</sup>

<sup>1</sup> On this topic, see [this excellent article](https://anarc.at/blog/2018-05-04-terminal-emulators-2/) written by Anarcat. See also https://stackoverflow.com/questions/3857052/why-is-printing-to-stdout-so-slow-can-it-be-sped-up.

<sup>2</sup> If using `Xterm`, setting the `fastScroll` resource to `true` in your `~/.Xresources` file produces a quite decent performance boost in terms of rendering speed: `XTerm*fastScroll: true`. Even thus, nonetheless, it is far behind modern terminal emulators, specially when it comes to large directories.
