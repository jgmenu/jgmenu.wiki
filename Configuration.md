For a complete definition of jgmenu configuration, see

  - [jgmenu(1)](https://github.com/johanmalm/jgmenu/blob/master/docs/manual/jgmenu.1.md) for config options  

  - [jgmenututorial(7)](https://github.com/johanmalm/jgmenu/blob/master/docs/manual/jgmenututorial.7.md) a step-by-step guide to build a menu  

This wiki document merely outlines a few steps to get started quickly.  

1. Create a jgmenu config file (~/.config/jgmenu/[jgmenurc](https://github.com/johanmalm/jgmenu/blob/master/noncore/config/jgmenurc)) with the command

    jgmenu init

You can also try some templates using, the interactive mode:

    jgmenu init -i

2. Consider menu positioning

Depending on your Window Manager and Panel, jgmenu may *guess* a position  
and alignment. If you are not content with this *guess*, set the  
following:

`menu_margin_x`, `menu_margin_y`, `menu_halign`, `menu_valign`

Alternatively, you may wish to set `at_pointer` to launch the menu at  
the mouse pointer

3. Icons

`icon_size` - set to 0 if you do not want icons
`icon_theme` - use this to overrule jgmenu's guess

4. Menu data

Leave `csv_cmd` as "pmenu" as you get started. There are more  
interesting options to tweak.

5. Add menu items

There are a number of ways in which this can be done. For example, try  
adding the following to `~/.config/jgmenu/prepend.csv`

    Web Browser,firefox,firefox
    Terminal,xterm,utilities-terminal
    ^sep()

See [jgmenututorial(7)](https://github.com/johanmalm/jgmenu/blob/master/docs/manual/jgmenututorial.7.md) for further details
