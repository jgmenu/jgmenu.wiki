obmenu-generator (by @trizen) produces menu data in openbox XML format.  
It can be with with jgmenu in at least two ways:  

1. Run this from a terminal:  

    jgmenu --csv-cmd="jgmenu_run ob --cmd='obmenu-generator -i'"  

2. Set the following in your ~/.config/jgmenu/jgmenurc:  

    csv_cmd = jgmenu_run ob --cmd='obmenu-generator -i'

For installation of obmenu-generator, see [obmenu-generator/INSTALL.md](https://github.com/trizen/obmenu-generator/blob/master/INSTALL.md)  

Ref:  

    git clone https://github.com/trizen/obmenu-generator.git

