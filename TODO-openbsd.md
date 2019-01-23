Fixes required for OpenBSD port
-------------------------------

  - [x] util.c: remove strcat() (commit 38e4e11a)

  - [x] xsettings.c:231: use snprintf() (commit 26ea4c2d)

  - [x] Replace "tar -T" in init module. It's not POSIX (commit 4ad9fcff)

  - [x] Fix xdg segfault (commit 38668235)
        Will retire this module shorly anyway (commit b2dade4f)

  - [x] jgmenu-pmenu.py: 437 KeyError for `Name_markup` (commit 3b4ba92)

  - [x] Remove ff-bookmarks (commit 42a1d68c)

  - [x] If xsettings is running but does not contain Gtk/FontName or
        Net/IconThemeName, we get "fatal: icon theme has to be set before
        icon_load()" (commit 38e4e11a)
