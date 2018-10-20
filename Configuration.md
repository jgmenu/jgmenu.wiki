# Configuration

References:

  - [jgmenu(1)](https://github.com/johanmalm/jgmenu/blob/master/docs/manual/jgmenu.1.md) - the complete reference document

  - [jgmenututorial(7)](https://github.com/johanmalm/jgmenu/blob/master/docs/manual/jgmenututorial.7.md) - a step-by-step tutorial on building a menu

This page does not cover anything which is not already covered in the above references. It merely aims to offer a few sign-posts to get started quickly.

### Create a config file

Create a jgmenu config file (~/.config/jgmenu/[jgmenurc](https://github.com/johanmalm/jgmenu/blob/master/noncore/config/jgmenurc)) with the command  

    jgmenu init

You can also try some templates using, the interactive mode:

    jgmenu init -i

### Set menu positioning

Depending on your Window Manager and Panel, jgmenu may *guess* a position and alignment. If you are not content with these, try changing the following:

  - `menu_margin_x`  
  - `menu_margin_y`  
  - `menu_halign`  
  - `menu_valign`

Alternatively, you may wish to set `at_pointer` to launch the menu at  
the mouse pointer

### Icons

  - Define `icon_theme` if you wish to overrule the default  
  - Set `icon_size = 0` if you do not want icons  

### Menu data

Leave `csv_cmd = pmenu` as you get started.

### Add menu items

Create `~/.config/jgmenu/prepend.csv` and add the following

    Web Browser,firefox,firefox
    Terminal,xterm,utilities-terminal
    ^sep()

See [jgmenututorial(7)](https://github.com/johanmalm/jgmenu/blob/master/docs/manual/jgmenututorial.7.md) for other methods.
