TIMELINE
========

New features (0-12 months)
--------------------------

* Add fields and add `working_dir` to lx output

    4 comment  
    5 working directory (start in $HOME be default)  
    6 meta data (e.g. categories to enable filter buttons)  
    7 startup_notify  
    8 strict_xdg_exec (no sh -c '' etc)  

* i18n
* widgets
* ^filter() and AND/OR search
* ^rootpipe
* HiDPI support
* icons in pipe-menus
* custom key bindings
* scroll bar

New features (12-24 months)
---------------------------

* Support for adding favourites in real-time (e.g. keyboard shortcut for locking menu-item onto the root menu - or similar)
* Inline expansion of menus

Changes at v2.0
---------------

* Set `tint2_look=0` by default to increase out-of-box consistency
* Retire 'xdg' module

Historic releases
-----------------

| Version  | Date        | New key feature(s)        | C      | python  | shell
| :---     | :---        | :---                      | :---   | :---    | :---
| v0.1     | 26-Jan-2015 | working menu              | 638    | 0       |
| v0.2     | 17-May-2016 | transparency              | 1336   | 0       | 13
| v0.3     | 20-Jul-2016 | icons                     | 1978   | 0       | 13
| v0.4     | 03-Oct-2016 | pmenu, xsettings          | 2882   | 159     | 33
| v0.5     | 21-Feb-2017 | search, long-running mode | 4782   | 250     | 94
| v0.6     | 16-Jul-2017 | tint2 integration, lx     | 6646   | 408     | 106
| v0.7     | 08-Oct-2017 | pipemenus, sub-windows    | 7458   | 408     | 157
| v0.8     | 08-Jan-2018 | simplify CLI              | 7675   | 416     | 106
| v0.9     | 21-May-2018 | init                      | 8138   | 563     | 151
| v1.0     | 08-Jun-2018 | auto-refresh              | 8252   | 563     | 150
| v1.1     | 07-Jul-2018 | ^root()                   | 8343   | 567     | 160
| v1.2     | 23-Aug-2018 | menu height, center align | 8563   | 593     | 161
| v1.3     | 18-Sep-2018 | columns                   | 8610   | 593     | 148
| v1.4     | 23-Oct-2018 | ^sep() formatting         | 8693   | 598     | 148
| v1.5     | 23-Nov-2018 | improve ob module         | 8997   | 598     | 151

Note: Code line count excludes tests/ and noncore/

