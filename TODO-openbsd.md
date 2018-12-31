Fixes required for OpenBSD port
-------------------------------

  - [x] util.c: remove strcat()

  - [ ] xsettings.c:231: use snprintf()

  - [ ] Replace "tar -T" in init module. It's not POSIX

  - [x] Fix xdg segfault (commit 38668235)
        Will retire this module shorly anyway (but still wanted to fix bug)

  - [x] jgmenu-pmenu.py: 437 KeyError for 'Name_markup' (commit 3b4ba92)

  - [ ] Remove ff-bookmarks

  - [ ] If xsettings provide font='' and theme='', we get
        "fatal: icon theme has to be set before icon_load()"
