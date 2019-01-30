Roadmap
=======

Ticked items are complete and will be included in the next release.  

Changes at v2.0
---------------

* [x] Retire 'xdg' module

* [x] Do not install 'ff-bookmarks' and 'places' - just leave it in noncore/ for reference or manual install (too time-consuming to maintain across OSs)

New features (0-12 months)
--------------------------

* [x] Prepare for OpenBSD port [list of issues](TODO-openbsd)

* [x] Add i18n config option for the openbox module

* [x] ^filter() and OR search

* [ ] widgets

    - [ ] Add tab support for moving betweeen widgets and applications
          (e.g. widgets_kb_grabbed())
    - [ ] Parse align field
    - [ ] Strip space from widget action

* Improve 'lx'

    - [x] Output categories as metadata
    - [ ] Use desktop specific flags  
    - [ ] Add 'comment' to csv_name_format (%c)  
    - [ ] Triple quote all variables if they contain commas (not just name and exec)  
    - [ ] Apply csv_name_format to directories too  
    - [ ] Fix bug: JGMENU_NO_DIRS=1 with append and prepend doesn't work  
    - [ ] If no menu file or no root dir, write tempfile with <All />  
          This allows lx to run even if no menu package exists (albeit without directories).
    - [ ] Read the above temp file if "--no-dir" specified (puts item in alphabetical order without having to do a qsort)  
    - [ ] Deal with xfce-applications.menu. Currently libmenu-cache can't read it because the root-item has the wrong name.  
    - [ ] Support JGMENU_SINGLE_WINDOW=1  
    - [ ] Check that .desktop files are not Unicode in order to avoid segfault (add unit test)  
    - [ ] Write some unit tests (incl. nested menus)  
    - [ ] Parse %% correctly in 'Exec=' field (isuse #68)  
    - [ ] Remove % items ina more sophisticated way  

* [ ] Add strict xdg compliant execl function (i.e. without "sh -c" wrapper)

* Extend API whilst remaining backward compatible. Add CSV fields:

    - [ ] 6 strict_xdg_exec (for no sh -c '' etc)  
    - [ ] 7 startup_notify  

* Improve columns implementation  

    - [ ] Support moving left/right between columns  
    - [ ] Deal with menu_width correctly  
    - [ ] Deal with menu_height (incl dyamic mode) correctly  

* [ ] Add better timer support

* [ ] ^rootpipe

* [ ] HiDPI support (issue #37)

New features (12-24 months)
---------------------------

* icons in pipe-menus

* custom key bindings

* scroll bar

* Support for adding favourites in real-time (e.g. keyboard shortcut for locking menu-item onto the root menu - or similar)

* Inline expansion of menus


