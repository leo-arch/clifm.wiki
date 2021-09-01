# Statistics

All the following tests were executed on exactly the same system (Xterm, Openbox, Arch Linux, Intel 2 cores 2400 Mhz, 4Gb, SSD) using CliFM v1.2.1 (master, [af45be65](https://github.com/leo-arch/clifm/commit/af45be65076dfa3b9411a90e302df5f67cf6321f)) on August 31, 2021.

## 1) Memory usage (listing 4079 files)

Data retrieved via `htop`

| Application | Resident | Shared
| --- | --- | --- |
| ranger | 44692 | 9372 |
| rnr |20696 | 8236 |
| xplr | 13512 | 5228 |
| lf | 11564 | 3564 |
| mc | 11324 | 8280 |
| broot | 11308 | 5668 |
| vifm | 7660 | 4268 |
| clex | 7396 | 3088 |
| fff | 6580 | 3480 |
| joshuto | 6492 | 4460 |
| **clifm** | **6304** | **3648** |
| **clifm (stealth)** | **5520** | **3276** |
| nnn | 3768 | 3896 |
| pilot | 3308 | 2796 |

## 2) Disk usage

Data retrieved via: `du -h`

### a) Binary size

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
| /usr/bin/nnn | 116K |

<sup>1</sup> Size in bytes: `422320  /usr/bin/clifm` and `424384  /usr/bin/clex` \
<sup>2</sup> If compressed via `upx(1)` we get a much smaller binary size: 164k.

### b) Package size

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
| fff | 45.39 KiB |

## 3) Performance (listing 4079 files)

### a) SysCalls

Data retrieved using `strace -c`

| Application | Syscalls |
| --- | --- |
| joshuto | 109059 |
| lsd | 72677 |
| xplr | 29805 |
| **clifm** | **19461** |
| ranger | 15942 |
| exa |  17604 |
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

### b) Listing time (CliFM vs ls)

Data retrieved using `time`

| Application | Time (normal mode) | Time (detail mode) |
| --- | --- | --- |
| lsd | real  0m0.470s | real  0m0.522s |
| exa | real  0m0.265s | real  0m0.274s |
| ls | real  0m0.121s | real  0m0.170s |
| **clifm** | **real  0m0.112s** | **real  0m0.143s** |
| **clifm (light)** | **real 0m0.073s** | **real  0m0.116s** |

## Conclusion

CliFM performs quite well in each of the testing fields, positioning itself among the two or three most performant terminal file managers for Unix systems.

However, even if it would have resulted last, the worst in each field of comparison, it would still beat all the remaining applications hands down in one single, but crucial respect: CliFM is the only true, 100% Command Line Interface File Manager.