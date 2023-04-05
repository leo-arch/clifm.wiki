# :books: Frequently Asked Questions (work in progress)

---

### :large_blue_diamond:   How do I clear the screen?

To clear the screen just enter `rf` (`.` will do the trick as well). You can also press <kbd>Enter</kbd> (on an empty line) or <kbd>Ctrl-l</kbd>.

---

### :large_blue_diamond: How do I change the color scheme?
> Contributed by [theRoboxx](https://github.com/theRoboxx)

Either via the command line (`--color-scheme=NAME`), permanent via the **`ColorScheme`** option in the [main configuration file](https://github.com/leo-arch/clifm/wiki/Specifics#configuration-file), or temporary for preview purposes using the [cs command](https://github.com/leo-arch/clifm/wiki/Introduction#cs-colorschemes-edit-app-n-name-name), for instance,
```
cs mytheme
```
Enter `cs` (or `cs <TAB>`) to get a list of available color schemes.
 
By default, clifm ships several themes, though more can be found in our [colors repository](https://github.com/leo-arch/clifm-colors).

For more details and custom theming visit the [wiki](https://github.com/leo-arch/clifm/wiki/Customization#theming).

---

### :large_blue_diamond: How do I import my aliases?

Use the [alias import](https://github.com/leo-arch/clifm/wiki/Customization#3-importing-aliases) command. Example:

```sh
alias import ~/.bashrc
```

---

:woman_shrugging: The answer you're looking for isn't here? Please [request it to be added to this FAQ page](https://github.com/leo-arch/clifm/issues/207).