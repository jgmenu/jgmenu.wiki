config file
-----------

Add "jgmenu" to one of "modules-{left,center,right} in the "[bar/foo]" section.  
For example:
~~~dosini
[bar/example]
modules-left = jgmenu bspwm i3
~~~

Also add:
~~~dosini
[module/jgmenu]
type = custom/text
content-padding = 2
content = menu
click-left = "jgmenu_run >/dev/null 2>&1 &"
~~~