Widgets is a new feature.  The API is closing to freezing, but might still change.

Until it's officially added to the jgmenu(1) man page, this document gives a few pointers to those who want to dabble with it.  

From v0.8, lines beginning with '@' in jgmenu flavoured CSV files are parsed in accordance with the following syntax:  

    @type,action,x,y,w,h,r,halign,valign,fgcol,bgcol,content  

where "type" could be any of the following  

  - rect  
  - search  
  - icon  

and  

  - action specifies what to do when clicked (not yet implemented)  
  - (x, y) specifies margin  
  - (w, h) specifies size  
  - r specifies corner radius  
  - fgcol, bgcol use the same syntax as jgmenu (e.g. rrggbb #aa)  
    fgcol additionally accepts 'auto' to use the jgmenurc's color_norm_fg
  - content specifies icon_path or text  

halign and valign have not yet been implemented.  

"rect" has a 1px thick border drawn using fgcol  

So for example, if you add the following to ~/.config/jgmenu/prepend.csv  

```
@icon,,5,10,48,48,0,left,top,,,/usr/share/icons/ArchLabs-Dark/48x48/places/distributor-logo-archlabs.png
@rect,,58,14,130,40,3,left,top,#aaaaaa 15,#000000 0,content
@search,,58,14,130,40,3,left,top,#aaaaaa 90,#222222 3,Type to search...

Browser,firefox,firefox
File manager,pcmanfm,system-file-manager
Terminal,termite,utilities-terminal
^sep()
```

and set some sensible padding values in ~/.config/jgmenu/jgmenurc e.g.  

```
menu_padding_top    = 63
sub_padding_top    = 5
```

you get the following  

[![2018-01-21-204627_1024x600_scrot.th.png](https://cdn.scrot.moe/images/2018/01/21/2018-01-21-204627_1024x600_scrot.th.png)](https://cdn.scrot.moe/images/2018/01/21/2018-01-21-204627_1024x600_scrot.png)  

[![2018-01-21-204734_1024x600_scrot.th.png](https://cdn.scrot.moe/images/2018/01/21/2018-01-21-204734_1024x600_scrot.th.png)](https://cdn.scrot.moe/images/2018/01/21/2018-01-21-204734_1024x600_scrot.png)  


