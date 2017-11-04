[[File:Client-X4X.png|alt=Client-X4X.png]]

-   Author: [[Georg Schild|Dangertools]]
-   Latest version: [0.3.4](http://sourceforge.net/project/showfiles.php?group_id=152896)
-   Homepage: <http://x4x.sourceforge.net>
-   Development language: [java](http://java.sun.com)
-   User interface: [XWidgets](http://crosswidgets.sourceforge.net)
-   Screenshots: [1 (SWT)](http://sourceforge.net/dbimage.php?id=109894) - [2 (Qt Jambi)](http://sourceforge.net/dbimage.php?id=109890) - [3 (Swing)](http://sourceforge.net/dbimage.php?id=109892)

X4X is an almost complete client written in java using [XWidgets](http://crosswidgets.sourceforge.net) as UI. Atm we use almost all playback/playlist/medialib -functions from xmms2, since 0.2 a first set of [plugins](http://x4x.sourceforge.net/wiki/index.php/X4X_Plugins) as well as random playback is also supported. X4X can integrate itself into kde (qt), gtk (swt), native (qt and swt) and not native (swing) environments using XWidgets.

X4X finally works fine on Microsoft Windows. Get x4x-win32-full-\*.zip from the downloadpage

<font color="red">Development of X4X is stopped, use other nice clients instead</font>

What makes X4X better then the rest
-----------------------------------

-   Fast and nice gui, all basic functionality in one window ([screenies](http://sourceforge.net/project/screenshots.php?group_id=152896))
-   Treebrowser for various sources (file://, <smb://>, daap://, cdda://)
-   Playlistmanagement
-   Random playback
-   Equalizer
-   [Keybindings](http://x4x.sourceforge.net/wiki/index.php/Shortcuts) for almost everything
-   Connection-browser (incl. optional mdns support) **or** autostart xmms2d (if the user wants)
-   Systemtray
-   -noX start option - doesn't open the mainwindow if a systemtray is present
-   Ability to change xmms2's settings
-   Due to XWidgets X4X has the ability to integrate into every environment (See screenshots)
-   Support plugins (UI, Output)
-   Runs on windows (and everywhere else where java6 and swig are available)
-   Also works with **[mpd](http://www.musicpd.org)**, the music player daemon

Dependencies
------------

-   JDK6 (get one from [1](http://java.sun.com))
-   Apache Ant &gt;=1.6
-   Xmms2 DrJekyll or -devel right before DrJekyll
-   SWIG &gt;=1.3.25 (from [2](http://www.swig.org))
-   XWidgets 0.1.1 (from [3](http://crosswidgets.sourceforge.net) or get the Swing-only binary package from our [downloadpage](http://sourceforge.net/project/showfiles.php?group_id=152896) - Note that this Version of XWidgets only contains the Swing code, nothing else
-   JmDNS 1.0 for **optional** mdns support

Support
-------

Either via [\#x4x](irc://chat.freenode.net/x4x) or the [mailinglist](http://sourceforge.net/mail/?group_id=152896) x4x-general.

Ebuilds are available at [4](http://x4x.sourceforge.net/wiki/index.php/Ebuilds). You will also find ebuilds for XWidgets and Xmms2 there.
