Fixes required for OpenBSD port
-------------------------------

  - [ ] util.c:133: use strlcat()

  - [ ] xsettings.c:231: use snprintf()

  - [ ] Replace "tar -T" in init module. It's not POSIX

  - [x] Fix xdg segfault (commit 38668235)
        Will retire this module shorly anyway (but still wanted to fix bug)

  - [ ] jgmenu-pmenu.py: 437 KeyError for 'Name_markup'

  - [ ] Remove ff-bookmarks

  - [ ] If xsettings provide font='' and theme='', we get
        "fatal: icon theme has to be set before icon_load()"
