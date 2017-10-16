Look
----

In jgmenu, set `tint2_look = 1` (default value) to make jgmenu do the following two things:

  - immitate the look of tint2 in terms of colour, font, margin, padding and position
  - read tint2 environment variables to aid positioning (via a UNIX socket if jgmenu is already running)

Other config variables in jgmenurc will overrule any tint2 settings, so start with all other lines commented out.

Button, launcher and execp
--------------------------

There are at least three ways to integrate jgmenu with the tint2 panel:

| tint2 component | `panel_item` key |
| :---            | :---             |
| button          | P                |
| execp           | E                |
| launcher        | L                |


### button

Add the letter *P* to `panel_items` in tint2rc. For example `panel_items = PTSBC`.

Add the following to tint2rc

```
button = new
button_icon = /path/to/favourite_icon.png
button_lclick_command = jgmenu_run
```

### execp

Add the letter *E* to `panel_items` in tint2rc. For example `panel_items = ETBC`.

Add something like this to tint2rc

```
execp = new
execp_command = echo "menu"
execp_interval = 0
execp_has_icon = 0
execp_lclick_command = jgmenu_run
execp_font = Roboto Condensed, 12
execp_font_color = #444444 100
```

### launcher

Use tint2conf and drag the launcher jgmenu.desktop to the panel.

Alternatively, add the following to tint2rc:

  - the letter *L* to `panel_items`
  - `launcher_item_app = jgmenu.desktop`


Known issues
------------

On some older versions of tint2 (i.e. v0.11), the full path to the desktop file  
is required.

