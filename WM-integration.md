  * [[openbox|openbox]]
  * [[dwm|dwm]]
  * [[compton|compton]]
  * [[super-key|super-key]]

## i3

In i3 it would probably seem most natural to bind a key-combination to jgmenu.
For example, like this:

    bindsym $mod+z exec jgmenu_run


i3 provides no way to access the root window, a right-click can be bound
on the status bar like this.

    bar {
            bindsym button3 exec --no-startup-id jgmenu_run
    }


