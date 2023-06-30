# Table of contents
* [General considerations](#general-considerations)
* [Icons](#icons)
* [Keybindings](#keybindings)
* [Image previews](#image-previews)
* [FZF](#fzf)
* [Warning prompt](#warning-prompt-solaris)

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

You most likely need to install an emoji fonts package. See the [icons section](https://github.com/leo-arch/clifm/wiki/Advanced/#icons-smirk).

---

## Keybindings

Consult the [keybindings section](https://github.com/leo-arch/clifm/wiki/Introduction#keybindings-issues).

---

## Image previews

Issues are normally caused by some missing dependency. Consult the [image previews section](https://github.com/leo-arch/clifm/tree/master/misc/tools/imgprev) and the [description page of the fzfnav-BFG plugin](https://github.com/leo-arch/clifm/wiki/Advanced#bfg---clifms-files-previewer).

---

## FZF

Consult the [TAB completion page](https://github.com/leo-arch/clifm/wiki/Specifics#troubleshooting-fzf).

---

## Warning prompt (Solaris)

Out of the box, the warning prompt is broken in Solaris (running with Readline 6.3, which is probably the source of the problem, rather than Solaris itself). As a workaround, remove the color codes from the `WarningPrompt` field, either in your prompts file (via `prompt edit`) or in the color scheme file (via `cs edit`) as follows:

```sh
#WarningPrompt="\[\e[00;02;31m\](!) > "
WarningPrompt="(!) > "
```
