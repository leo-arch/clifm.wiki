# Table of contents
* [General considerations](#general-considerations)
* [Icons](#icons)
* [Keybindings](#keybindings)
* [Image previews](#image-previews)
* [FZF](#fzf)
* [Warning prompt](#warning-prompt)
* [Recursive search](#recursive-search-not-working-on-windows)
* [Backslashes](#backslashes-not-working-on-some-terminals)
* [Color support](#clifm-runs-without-colors)
* [Colors on Alacritty](#no-dimmed-colors-on-alacritty)
* [Bulk rename/remove](#bulk-renameremove-not-working)

---

## General considerations

Issues may steam from different sources: a configuration conflict, your environment, or, finally, **clifm** itself.

**1. Configuration**

If you ever run into issues, it is recommended to run in [stealth mode](https://github.com/leo-arch/clifm/wiki/Specifics#stealth-mode) (`clifm -S`), so that **clifm** runs with default values skipping all configuration files. If the issue is gone, you most likely have a configuration problem. In this case (once running again in normal mode), you can run `config dump` to list settings and their current values, highlighting those differing from default values.

Instead of running in stealth mode, you can also run under a new [profile](https://github.com/leo-arch/clifm/wiki/Specifics#profiles) (for example, `clifm -P testing`), regenerating thus all configuration files.

As a last resource, you can also generate a fresh config file via the `config reset` command (a backup of the old config file is created, in case you want to revert changes).

**2. Environment**

Your system environment can be sometimes a source of issues. To make sure your current issue is not related to your environment, run **clifm** in [secure environment mode](https://github.com/leo-arch/clifm/wiki/Specifics#security) (`clifm --secure-env-full`). If the issue is gone, you need to troubleshot your environment.

**3. Give us a call**

If the issue persists, you can always [open a new issue](https://github.com/leo-arch/clifm/issues).

---

## Icons

### Icons are just empty squares 

You most likely need to install an emoji fonts package (or [icons-in-terminal](https://github.com/sebastiencs/icons-in-terminal#installation) or some patched [Nerdfont](https://www.nerdfonts.com/)). Consult the [Icons page](https://github.com/leo-arch/clifm/wiki/Advanced/#icons-smirk).

### Too little space between icons and file names

Consult the [issues section of the Icons page](https://github.com/leo-arch/clifm/wiki/Advanced/#issues-with-icons).

---

## Keybindings

Consult the [keybindings section](https://github.com/leo-arch/clifm/wiki/Introduction#keybindings-issues).

---

## Image previews

Issues are normally caused by some missing dependency, image misplacement, or image dimensions. Consult the [image previews section](https://github.com/leo-arch/clifm/tree/master/misc/tools/imgprev) if using the built-in previewer ([Shotgun](https://github.com/leo-arch/clifm/wiki/Advanced#shotgun)).

If using rather the fzfnav/BFG plugin, consult the [description page](https://github.com/leo-arch/clifm/wiki/Advanced#bfg---clifms-files-previewer).

---

## FZF

Consult the [Tab completion page](https://github.com/leo-arch/clifm/wiki/Specifics#troubleshooting-fzf).

---

## Warning prompt

If using a Readline version prior to 7.0<sup>1</sup> you might experience some glitches in the warning prompt.<sup>2</sup> As of now, there are three possible workarounds:

1. Remove the color codes from the `WarningPrompt` field, either in your prompts file (via `prompt edit`) or in the color scheme file (via `cs edit`) as follows:

```sh
#WarningPrompt="\[\e[00;02;31m\](!) > "
WarningPrompt="(!) > "
```

2. Disable the warning prompt by setting `EnableWarningPrompt` to `false` (or running with `--no-warning-prompt`). See [this prompts file](https://github.com/leo-arch/clifm/blob/master/misc/solaris/prompts.clifm) specifically designed for this purpose.

3. Install a newer version of the library (7.0 or newer is recommended).

For example, Solaris 10 ships readline-4.2, and Openindiana Hipster 2023.05 ships readline-6.3. To install readline-7.0 on any of these platforms follows these instructions:

a. Install the library:
```sh
pkgadd -d http://get.opencsw.org/now
/opt/csw/bin/pkgutil -U
/opt/csw/bin/pkgutil -y -i libreadline7
/usr/sbin/pkgchk -L CSWlibreadline7 # list files
```

b. Link the `.so` file to the corresponding libraries directory:
`ln -s /opt/csw/lib/amd64/libreadline.so.7 /usr/lib/64/libreadline.so.7`

c. Compile against this library:
`gcc -o clifm *.c /usr/lib/64/libreadline.so.7 -ltermcap -lmagic -lnvpair ...`

<sup>1</sup> As of 2023, version 7.0 was released almost 7 years ago (September, 2016). \
<sup>2</sup> These glitches, caused by the `rl_redisplay` function, have been solved upstream in 7.0. See https://lwn.net/Articles/700983/

---

## Recursive search not working on Windows

Refer to [this issue](https://github.com/leo-arch/clifm/issues/264).

---

## Backslashes not working on some terminals

Some terminals, like `xonsh` and `nushell`, do not recognize backslashes as a escaping mechanism (which is **clifm**'s default). Refer to [this issue](https://github.com/leo-arch/clifm/issues/244) for a workaround.

---

## Clifm runs without colors

If **clifm** fails to recognize your terminal, it will run without colors. Try setting **$TERM** to some know value. Example:

```sh
TERM=xterm-256color clifm
```

For more information consult the [colors section](https://github.com/leo-arch/clifm/wiki/Customization#colors).

---

## No dimmed colors on Alacritty

If using a 256-colors or 24-bit color scheme, dimming doesn't work. For example: `2;38;5;140` produces the same color as `0;38;5;140`. There is nothing we can do in this regard, since supporting dimming only for the 0-7 color range is an Alacritty design decision. See https://github.com/alacritty/alacritty/issues/5733. The best thing you can do is to replace the dimmed color by an approximate one.

---

## Bulk rename/remove not working

When renaming/removing files in bulk (via the `br` or `rr` commands respectively), **clifm** attempts to open a temporary text file (with the list of files to be renamed/removed) via [Lira, our built-in files opener](https://github.com/leo-arch/clifm/wiki/Specifics#resource-opener). In case no opening application was found, the operation fails. In this case, try specifying the opening application yourself using the `:EDITOR` parameter. For example:

```sh
br *.pdf :nano
```

In this way you instruct **clifm** to open the temporary file with `nano`.
