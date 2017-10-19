The jgmenu config file
----------------------

Create a jgmenu config file (~/.config/jgmenu/[jgmenurc](https://github.com/johanmalm/jgmenu/blob/master/docs/jgmenurc)) with the command

```bash
jgmenu_run init
```

By default, jgmenu will guess appearance settings (e.g. colours and positioning) based on the tint2 config file if it exists or just use default settings. You can overrule any of these settings by uncommenting the appropriate variable in jgmenurc.

Here follow a small number of settings you may wish to review as you get started with jgmenu.

| Config variable           | Comment                                          |
| :---                      | :---                                             |
| at_pointer                | Set to 1 to launcher menu at mouse pointer       |
| multi_window              | Set to 0 to open submenus within the same window |
| icon_size                 | Set to 0 if you do not want icons                |
| icon_theme                | Use this to overrule jgmenu's guess which is based on xsettings, tint2rc and gtk theme |

If you do not use tint2, you will need to set the following (unless `at_pointer = 1`):

| menu_margin_x |
| menu_margin_y |
| menu_halign   |
| menu_valign   |

Read [JGMENU-CONFIG(1)](https://github.com/johanmalm/jgmenu/blob/master/docs/manual/jgmenu-config.1.md) for all configuration options.

Add menu items
--------------

Do add some menu items to the default menu, populate these two files:

    ~/.config/jgmenu/prepend.csv
    ~/.config/jgmenu/append.csv

For example, add the following to `~/.config/jgmenu/prepend.csv`

    Web Browser,firefox,firefox
    Terminal,xterm,utilities-terminal
    ^sep()

