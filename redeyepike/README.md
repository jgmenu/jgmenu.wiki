Red Eye Pike
============

A simple tint2 + jgmenu setup

[![2017-12-16-211922_1024x600_scrot.th.png](https://cdn.scrot.moe/images/2017/12/16/2017-12-16-211922_1024x600_scrot.th.png)](https://cdn.scrot.moe/images/2017/12/16/2017-12-16-211922_1024x600_scrot.png)

Requirements
------------

[tint2](https://gitlab.com/o9000/tint2)  
[jgmenu](https://github.com/johanmalm/jgmenu)  
[fontawesome](http://fontawesome.io/cheatsheet/)  
[ACYLS](https://github.com/worron/ACYLS)  

Colours
-------
background-image #3C3F45  
tint2-background #2C313C  
tint2-font #8FA1B3  
tint2-active_task #6BA4E7  

Installation
------------

Install tint2, fontawesome and jgmenu from your repo.

For example, on Arch Linux do:

```shell
sudo pacman -Syu tint2 ttf-font-awesome
wget https://aur.archlinux.org/cgit/aur.git/snapshot/jgmenu.tar.gz
tar xf jgmenu.tar.gz
cd jgmenu
makepkg -si
```

Install ACYLS and run it with the colour set to #8FA1B3

```shell
sudo pacman -S python-gobject python-lxml
cd ~/.local/share/icons
git clone https://github.com/worron/ACYLS.git
python3 ACYLS/scripts/run.py
```
