In order to launch jgmenu by simply pressing the super key, take the  
following steps.

Bind `jgmenu_run` to a key combination, for example Control + Escape.  

In openbox, that would like like

```
<keybind key="C-Escape">
  <action name="Execute">
    <command>jgmenu_run</command>
  </action>
</keybind>
```

Then install xcape and run the following:

```
xcape -e 'Super_L=Control_L|Escape'
```

