The installation process creates a desktop-file in
`~/.local/share/applications` or `$prefix/share/applications` if $prefix
is specified. This file can be used in panels such as tint2, plank and unity.

If you are building jgmenu yourself, the default values of the .desktop file
can be overridden by setting the environment variables listed below in
config.mk. This can save you having to edit the .desktop file every time you
`make install`.

  - `JGMENU_DESKTOP_EXEC`  
  - `JGMENU_DESKTOP_ICON`  

The default values are:

```bash
JGMENU_DESKTOP_EXEC="jgmenu_run"
JGMENU_DESKTOP_ICON="distributor-logo"
```

If you are using plank, just drag the icon onto the panel. Note that in  
plank, `JGMENU_DESKTOP_ICON` needs to contain the full path to the icon.

If you are using Ubuntu's Unity, prepend the `Exec` command with  
`env JGMENU_UNITY=1`. This prevents the Unity Launcher from flashing  
for 5+ seconds after the menu has been opened. For example:

```bash
JGMENU_DESKTOP_EXEC="env JGMENU_UNITY=1 jgmenu_run"
```
