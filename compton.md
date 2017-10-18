The X11 properties WM_NAME and WM_CLASS are set for the jgmenu window(s).

In order to avoid jgmenu shadows, add one of these lines to ~/.config/compton.conf:

```
shadow-exclude = [ "name = 'jgmenu'" ];
shadow-exclude = [ "class_g = 'jgmenu'" ];
```
