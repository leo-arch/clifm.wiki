# 1) Statistics

All the following tests were executed on exactly the same system (Xterm, Openbox, Arch Linux, Intel 2 cores 2400 Mhz, 4Gb, SSD) using CliFM v1.2.1 (master, [af45be65](https://github.com/leo-arch/clifm/commit/af45be65076dfa3b9411a90e302df5f67cf6321f)) on August 31, 2021.

## a) Memory usage

Data retrieved via `htop`

| Application | Resident (4079 files) | Resident (100000 files) |
| --- | --- | --- |
| ranger | 44692 | 537M |
| rnr | 20696 | fails |
| xplr | 13512 | 153M |
| lf | 11564 | 103M |
| mc | 11324 | 35M |
| broot | 11308 | fails |
| vifm | 7660 | 101M |
| clex | 7396 | 78M |
| fff | 6580 | 79M |
| joshuto | 6492 | 38M |
| df-show | 6476 | 78M |
| **clifm** | **6304** | **42M** |
| **clifm (stealth)** | **5520** | **42M** |
| nnn | 3768 | 10M |
| cfiles | 3076 | 98M |
| pilot | 3308 | 11M |

## b) Disk usage

Data retrieved via: `du -h`

### b.1) Binary size

| Binary | Size |
| --- | --- |
| /usr/bin/broot | 6.5M |
| /usr/bin/joshuto | 4.7M |
| /usr/bin/lf | 4.3M |
| /usr/bin/xplr | 3.2M |
| /usr/bin/mc | 1.3M |
| /usr/bin/vifm | 1.1M |
| /usr/bin/pilot | 736K |
| /usr/bin/clex | 416K<sup>1</sup> |
| **/usr/bin/clifm** | **416K**<sup>2</sup> |
| /usr/bin/show | 120K |
| /usr/bin/nnn | 116K |
| /usr/bin/cfiles | 44K |

<sup>1</sup> Size in bytes: `422320  /usr/bin/clifm` and `424384  /usr/bin/clex` \
<sup>2</sup> If compressed via `upx(1)` we get a much smaller binary size: 164k.

### b.2) Package size

Data retrieved via `pacman -Qi`

| Package | Installed size | 
| --- | --- |
| mc | 7.03 MiB |
| broot | 6.41 MiB |
| joshuto | 4.68MiB |
| lf | 4.30 MiB |
| xplr | 3.34MiB |
| vifm | 2.15 MiB |
| ranger | 1.86 MiB |
| **clifm** | **553.13 KiB** |
| clex | 435.13 KiB |
| rnr | 418.37 KiB |
| nnn | 326.52 KiB |
| df-show | 224.33 KiB |
| cfiles | 54.43 KiB |
| fff | 45.39 KiB |

## c) Performance

### c.1) SysCalls (listing 4079 files)

Data retrieved using `strace -c`

| Application | Syscalls |
| --- | --- |
| df-show | 173352 |
| cfiles | 131247 |
| joshuto | 109059 |
| lsd | 72677 |
| xplr | 29805 |
| exa |  17604 |
| ranger | 15942 |
| **clifm** | **13982** |
| clex | 13717 |
| fff | 13485 |
| broot | 11698 |
| mc | 7759 |
| pilot | 6508 |
| rnr | 4941 |
| **clifm (light)** | **4535** |
| nnn | 4304 |
| ls | 4156 |
| lf | 237 |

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

**`/usr/bin/clifm --list-and-quit --no-eln --no-files-counter --no-folders-first --no-classify --no-colors`:**
```sh
0.33user 0.55system 0:01.13elapsed 78%CPU (0avgtext+0avgdata 42576maxresident)k
0inputs+16outputs (0major+16782minor)pagefaults 0swaps
```

**`/usr/bin/ls -A`:**
```sh
0.32user 0.14system 0:00.71elapsed 66%CPU (0avgtext+0avgdata 25900maxresident)k
0inputs+0outputs (0major+6055minor)pagefaults 0swaps
```

**`/usr/bin/clifm --list-and-quit --no-eln --no-files-counter --no-folders-first --no-classify --no-colors --light-mode`:**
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
 
Benchmark #2: ./clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-folders-first ~/Documents/test/test2/testdir/
  Time (mean ± σ):     753.8 ms ±  10.4 ms    [User: 287.0 ms, System: 464.8 ms]
  Range (min … max):   740.0 ms … 771.0 ms    10 runs
 
Summary
  '/bin/ls -A ~/Documents/test/test2/testdir/' ran
    2.64 ± 0.05 times faster than './clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-folders-first ~/Documents/test/test2/testdir/'
```

**c.2) ls vs CliFM (light mode)**:
```sh
hyperfine '/bin/ls -A ~/Documents/test/test2/testdir/' './clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-folders-first --light-mode ~/Documents/test/test2/testdir/'
Benchmark #1: /bin/ls -A ~/Documents/test/test2/testdir/
  Time (mean ± σ):     285.1 ms ±   3.4 ms    [User: 222.4 ms, System: 62.0 ms]
  Range (min … max):   282.1 ms … 292.1 ms    10 runs
 
Benchmark #2: ./clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-folders-first --light-mode ~/Documents/test/test2/testdir/
  Time (mean ± σ):     244.9 ms ±   0.5 ms    [User: 169.0 ms, System: 75.1 ms]
  Range (min … max):   244.0 ms … 245.9 ms    12 runs
 
Summary
  './clifm --list-and-quit --no-eln --no-files-counter --no-classify --no-colors --no-folders-first --light-mode ~/Documents/test/test2/testdir/' ran
    1.16 ± 0.01 times faster than '/bin/ls -A ~/Documents/test/test2/testdir/'
```

---
As you can see, CliFM performs quite well in each of the testing fields, positioning itself among the two or three most performant terminal file managers for Unix systems.

However, **even if it would have resulted last, the worst in each field of comparison, it would still beat all the remaining applications hands down in one single, but crucial respect: CliFM is the only true, 100% Command Line Interface File Manager**.

# 2) Optimization

## Getting some extra performance

As you can see, CliFM is by itself quite fast by default. But if speed is still an issue, it is possible to get some extra performance:

**1. Disable the files counter**, used to print the amount of files contained by listed directories. Disabling this option produces a nice performance boost._<sup>1</sup>_

**2. Disable some features**: icons (if enabled), columns, sorted files, directories first, files capabilities check, files extension check, symlinks resolution, Unicode, colors, and, if already running without colors, file type indicators (classification):

```sh
clifm --no-colors --no-columns --no-classify --no-files-counter --no-unicode --no-folders-first --sort=0 --no-file-cap --no-file-ext --no-follow-symlink
```

**3. Run in light mode**. In default or normal mode, [fstatat(3)](https://www.man7.org/linux/man-pages/man3/fstatat.3p.html) is used to gather information about listed files. Since this function, especially when executed hundreds (and even thousands) of times, is quite time consuming, the **light mode**_<sup>2</sup>_ was implemented as an alternative listing process omitting all calls to this function. Compared to the normal mode, CliFM in light mode list files **40% faster**._<sup>3</sup>_
\
\
Note: When running in light mode, however, only basic file classification is performed, namely, that provided by the `d_type` field of a `dirent` struct (see [readdir(3)](https://linux.die.net/man/3/readdir)), so that we cannot know in advance if a file is readable by the current user, if it is executable, if it has capabilities, if it is SUID, SGID, if a symlink is broken, and so on. The file extension check is ignored as well, so that the color per extension feature is disabled.

Note 2: Bear in mind, however, that in case of `d_type` returning a value of `DT_UNKNOWN`, CliFM will fall back to **stat**(3) to get basic file classification: we might be facing a file system not returning the `d_type` value (in which case `DT_UNKNOWN` is returned for all file types), for example, loop devices.

**4. Limit listed files**. Because listing lots of files could be expensive and time consuming, you can also try to limit the amount of files printed for each visited directory (see the [`mf` command](https://github.com/leo-arch/clifm/wiki/Introduction#mf-num)).

**5. Run in stealth mode**. When running in stealth mode, no configuration file is read nor written, reducing thereby disk I/O to zero. Though default options are used in this case, you can still customize CliFM via command line options and environment variables.

**6. Compiling in/out a few features**:

    a) Compile with `-D_TOURBIN_QSORT` to use Alexey Tourbin faster qsort implementation instead of **qsort(3)**. \
    b) Compile out features you don't need to get a bit smaller, and thereby faster, executable. For example, to compile out icons and translation support:
```sh
clang ... -D_TOURBIN_QSORT -D_NO_GETTEXT -D_NO_ICONS ...
```

For more information consult the [compiling features in/out](https://github.com/leo-arch/clifm/blob/master/src/README.md#compiling-features-inout) section.

<sup>1</sup> Disable the files counter either via the `--no-files-counter` command line option, the `FilesCounter` option in the configuration file or the [`fc` command](https://github.com/leo-arch/clifm/wiki/Introduction#fc-filescounter-on-off-status).

<sup>3</sup> Enable the light mode using the `-y, --light-mode` command line option, the `LightMode` option in the configuration file or the [`lm` command](https://github.com/leo-arch/clifm/wiki/Introduction#lm-on-off).

<sup>2</sup> For more performance information consult the statistics section above.

## CliFM and terminal emulators

Despite the above, however, it is important to bear in mind that listing speed does not only depend on the program's code and enabled features, but also on the terminal emulator used.<sup>1</sup> Old, basic terminal emulators like `Xterm`, `Aterm`, and the `kernel built-in console` are really slow compared to more modern ones like `Urxvt`, `Lxterminal`, `ST`, and `Terminator`, to name just a few.<sup>2</sup>

<sup>1</sup> On this topic, see [this excellent article](https://anarc.at/blog/2018-05-04-terminal-emulators-2/) written by Anarcat.

<sup>2</sup> If using `Xterm`, setting the `fastScroll` resource to `true` in your `~/.Xresources` file produces a quite decent performance boost in terms of rendering speed: `XTerm*fastScroll: true`. Even thus, nonetheless, it is far behind modern terminal emulators, specially when it comes to large directories.
