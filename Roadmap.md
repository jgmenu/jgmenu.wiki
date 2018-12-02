Roadmap
=======

New features (0-12 months)
--------------------------

* Prepare for OpenBSD port [list of issues](TODO-openbsd)

* Extend API whilst remaining backward compatible. Add CSV fields:

    - [x] 4 working directory (start in $HOME be default)  
    - [ ] 5 meta data (include in search)  
    - [ ] 6 strict_xdg_exec (no sh -c '' etc)  
    - [ ] 7 startup_notify  

* Improve 'lx'

    - [x] Add "working_dir" to output (issue #49)
    - [ ] Use desktop specific flags

* [ ] i18n (on-the-fly translation of menu items)

* [ ] Add strict xdg compliant execl function (i.e. without "sh -c" wrapper)

* [ ] widgets

* [ ] ^filter() and AND/OR search

* [ ] ^rootpipe

* [ ] HiDPI support (issue #37)

Changes at v2.0
---------------

* [ ] Set `tint2_look=0` by default to increase out-of-box consistency

* [ ] Retire 'xdg' module

* [ ] Do not install 'ff-bookmarks' - just leave it in noncore/ for reference or manual install (too time-consuming to maintain across OSs)

New features (12-24 months)
---------------------------

* icons in pipe-menus

* custom key bindings

* scroll bar

* Support for adding favourites in real-time (e.g. keyboard shortcut for locking menu-item onto the root menu - or similar)

* Inline expansion of menus


