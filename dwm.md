Keyboard and mouse bindings
---------------------------

### Launch jgmenu with keyboard

To associate jgmenu with a keyboard shortcut (alt-F1 in this case), add the
following to the `keys[]` array in `config.h`

```C
{ MODKEY, XK_F1, spawn, {.v = jgmenucmd } },
```

In the `/* commands */` section, add

```C
static const char *jgmenucmd[]  = { "jgmenu_run", NULL };
```

Example jgmenurc to suit dwm:

```
tint2_look          = 0
menu_width          = 120
menu_margin_y       = 17
menu_margin_x       = 0
menu_padding_top    = 0
menu_padding_right  = 0
menu_padding_bottom = 0
menu_padding_left   = 0
menu_radius         = 1
menu_valign         = top
sub_spacing         = 0
item_margin_x       = 1
item_margin_y       = 1
item_height         = 17
sep_height          = 4
icon_size           = 0
arrow_width         = 8
```

### Launch jgmenu with mouse

To launch jgmenu on background right click or window title click, add the
following to the `buttons[]` array:

```C
{ ClkWinTitle, 0, Button1, spawn, {.v = jgmenucmd } },
{ ClkWinTitle, 0, Button3, spawn, {.v = jgmenucmd } },
{ ClkRootWin,  0, Button3, spawn, {.v = jgmenucmd } },
```

and add the following to jgmenurc

```
at_pointer          = 1
```

