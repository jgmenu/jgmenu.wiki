The jgmenu config file
----------------------

Create a jgmenu config file (~/.config/jgmenu/[jgmenurc](https://github.com/johanmalm/jgmenu/blob/master/noncore/confifg/jgmenurc)) with the command

```bash
jgmenu init
```

By default, jgmenu will guess appearance settings (e.g. colours and positioning) based on the tint2 config file if it exists or just use default settings. You can overrule any of these settings by uncommenting the appropriate variable in jgmenurc.

Here follow a small number of settings you may wish to review as you get started with jgmenu.

| Config variable              | Comment                                     |
| :---                         | :---                                        |
| at_pointer                   | Set to 1 to launch menu at mouse pointer    |
| menu_margin_x, menu_margin_y | Unless you use tint2 or set `at_pointer = 1`, you will need to set these to position the menu correctly |
| menu_halign, menu_valign     | As above                                    |
| icon_size                    | Set to 0 if you do not want icons           |
| icon_theme                   | Use this to overrule jgmenu's guess which is based on xsettings, tint2rc or gtk theme |
| csv_cmd                      | It is set to pmenu by default. Change to xdg, lx or ob if you prefer (see their individual man pages for more info) |


Read [JGMENU(1)](https://github.com/johanmalm/jgmenu/blob/master/docs/manual/jgmenu.1.md) for all configuration options.

Add menu items
--------------

To add menu items to the root menu, populate these two files:

    ~/.config/jgmenu/prepend.csv
    ~/.config/jgmenu/append.csv

For example, try adding the following to `~/.config/jgmenu/prepend.csv`

    Web Browser,firefox,firefox
    Terminal,xterm,utilities-terminal
    ^sep()

