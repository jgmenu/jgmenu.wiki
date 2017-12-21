config file
-----------

Add "jgmenu" to one of "modules-{left,center,right} in the "[bar/foo]" section.  
For example:

    [bar/example]
    modules-left = jgmenu bspwm i3

Also add:

    [module/jgmenu]
    type = custom/script
    label-padding = 2
    interval = 120
    exec = echo "menu"
    click-left = "jgmenu_run >/dev/null 2>&1 &"
