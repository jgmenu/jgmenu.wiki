Ubuntu Unity

The installation process creates a desktop-file in
`$prefix/share/applications` (or `~/.local/share/applications` 
if $prefix is set to $HOME).

If using default desktop file (which simply executes `jgmenu_run`)
in Ubuntu's Unity panel, the launcher will flash for 5-7 seconds
and you will not be able to click it again during this time.

To prevent this from happening, prepend the `Exec=` command with  
`env JGMENU_UNITY=1`. For example:

```bash
Exec=env JGMENU_UNITY=1 jgmenu_run
```

