# Comparison

All the following benchmarks were executed on exactly the same system (Xterm, Openbox, Archlinux, Intel 2 cores 2400 Mhz, 4Gb, SSD)

## 1) Memory usage (Listing 4079 files):

Data retrieved via `htop`

| Application | Resident | Shared
| --- | --- | --- |
| ranger | 44692 | 9372 |
| rnr |20696 | 8236 |
| lf | 11564 | 3564 |
| mc | 11324 | 8280 |
| broot | 11308 | 5668 |
| vifm | 7660 | 4268 |
| fff | 6580 | 3480 |
| **clifm** | 6328 | 3648 |
| **clifm (stealth)** | 5696 | 3376 |
| **clifm (stealth/light)** | 4420 | 3668 |
| nnn | 3768 | 3896 |

## 2) Disk usage:

Data retrieved via: `du -h /bin/{broot,mc,vifm,clifm,nnn}`

### a) Binary size

| Binary | Size |
| --- | --- |
| /usr/bin/broot | 6.5M |
| /usr/bin/lf | 4.3M |
| /usr/bin/mc | 1.3M |
| /usr/bin/vifm | 1.1M |
| **/usr/bin/clifm** | 416K |
| /usr/bin/nnn | 116K |

### b) Package size

Data retrieved via `pacman -Qi`

| Package | Installed size | 
| --- | --- |
| mc | 7.03 MiB |
| broot | 6.41 MiB |
| lf | 4.30 MiB |
| vifm | 2.15 MiB |
| ranger | 1.86 MiB |
| **clifm** | 553.13 KiB |
| rnr | 418.37 KiB |
| nnn | 326.52 KiB |
| fff | 45.39 KiB |

## 3) Performance (listing 4079 files)

Data retrieved using `time strace -c`

### a) SysCalls

| Application | Syscalls |
| --- | --- |
| lsd | 54344 |
| ranger | 15947 |
| exa |  12983 |
| **clifm** | 15414 |
| fff | 13607 |
| broot | 11701 |
| mc | 7749 |
| ls -l | 7326 |
| rnr | 5337 |
| nnn | 4320 |
| **clifm (light)** | 4136 |
| **clifm (stealth/light)** | 4060 |

### b) Listing time

| Application | Time |
| --- | --- |
| exa | real  0m0.394s
| **clifm** | real  0m0.356s
| lsd | real  0m1.239s
| ls -l | real  0m0.188s
| **clifm (light)** | real  0m0.130s
| **clifm (stealth/light)** | real  0m0.114s
