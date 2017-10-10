Add the following to config.h

In the `/* commands */` section, add

```C
static const char *jgmenucmd[]  = { "jgmenu_run", NULL };
```

To launch jgmenu on background right click, window title click, add the
following to the `buttons[]` array:

```C
	{ ClkWinTitle,          0,              Button1,        spawn,          {.v = jgmenucmd } },
	{ ClkWinTitle,          0,              Button3,        spawn,          {.v = jgmenucmd } },
	{ ClkRootWin,           0,              Button3,        spawn,          {.v = jgmenucmd } },
```

To associate jgmenu with a keyboard shortcut (alt-F1 in this case), add the
following to the `keys[]` array:

```C
	{ MODKEY,                       XK_F1,     spawn,          {.v = jgmenucmd } },
```





