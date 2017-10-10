To bind jgmenu to a keyboard shortcut (ctrl-escape in this case), add the following to the `<keyboard></keyboard>` section of `~/.config/openbox/rc.xml`

```
    <keybind key="C-Escape">
      <action name="Execute">
        <command>jgmenu_run</command>
      </action>
    </keybind>
```
