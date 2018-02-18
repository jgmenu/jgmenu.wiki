keyboard shortcut
-----------------

To bind jgmenu to a keyboard shortcut (ctrl-escape in this case), add the following to the `<keyboard></keyboard>` section of `~/.config/openbox/rc.xml`

```
<keybind key="C-Escape">
  <action name="Execute">
    <command>jgmenu_run</command>
  </action>
</keybind>
```

autostart
---------

To start jgmenu in the background during the boot process, add the following to `~/.config/openbox/autostart`

```bash
(sleep 2s; jgmenu --hide-on-startup) &
```

mouse bind
----------

To bind jgmenu to a mouse event (right click on root window in this case), add the following to the `<mouse><context name="Root"></context></mouse>` section of `~/.config/openbox/rc.xml`  
    
```bash
<mousebind button="Right" action="Release">
  <action name="Execute">
    <command>jgmenu_run</command>
  </action>
</mousebind>
```

Note: `action="Press"` can be used instead of `action="Release"` (fix post v0.8)  
