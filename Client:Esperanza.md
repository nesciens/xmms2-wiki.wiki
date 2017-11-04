[[File:Client-Esperanza.png|alt=Client-Esperanza.png]]

-   Author: Tobias Rundström
-   Latest version: 0.4.0
-   Homepage: (this page)
-   Development language: C++
-   User interface: Qt4
-   Screenshots: See [below](#features)

Intro
-----

Esperanza is a client written with C++ / Qt4 and aims to be cross-platform goodness for everyone. The client is written by [[Tobias Rundström|User:Tobias Rundström]].

Please see the [[Roadmap|Client:Esperanza/Roadmap]] for new and upcoming features.

Features
--------

-   Sleek, uncomplicated UI ([screen](http://people.xmms2.org/~tru/screens/esperanza/0.2/ui.png))
-   Albumart in the playlist ([screen](http://people.xmms2.org/~tru/screens/esperanza/0.2/ui.png))
-   Medialib search window ([screen](http://people.xmms2.org/~tru/screens/esperanza/0.2/mlib.png))
-   Medialib browse window
-   Strong focus on keyboard handling
-   [Growl](http://www.growl.info) support on MacOSX ([screen](http://people.xmms2.org/~tru/screens/esperanza/0.1/growl.png))
-   Server browser (with mDNS support) ([screen](http://people.xmms2.org/~tru/screens/esperanza/0.2/server.png))
-   Customization support ([screen](http://people.xmms2.org/~tru/screens/esperanza/0.2/pref.png))
-   Windows support ([screen](http://people.xmms2.org/~tru/screens/esperanza/0.2/win32.png))
-   Mini-mode ([screen](http://people.xmms2.org/~tru/screens/esperanza/0.2/mini.png))
-   Last.fm browser

News
----

[ChangeLog](http://git.xmms2.org/xmms2/esperanza/tree/ChangeLog) (will be updated with any version)

### Esperanza 0.4.0 (2007-08-13)

Finally 0.4.0 is released. Thanks for all help finding bugs and testing.

[Download.](http://people.xmms2.org/~tru/esperanza/0.4/)

### Esperanza 0.4.0rc1 (2007-08-01)

A new Release Candidate is up. Please test and report bugs.

[Download.](http://people.xmms2.org/~tru/esperanza/0.4/)

### Esperanza 0.3.0 (2007-04-20)

Release is up.

[ChangeLog.](http://git.xmms2.org/xmms2/esperanza/tree/ChangeLog)

[Download.](http://people.xmms2.org/~tru/esperanza/0.3/)

### Esperanza 0.3.0rc1 (2007-04-10)

This is the first release candidate for the 0.3.0 that probably will happen together with DrJekyll. Please test this. But be aware that it only works with DrI+WIP+TEST4.

[ChangeLog.](http://git.xmms2.org/xmms2/esperanza/tree/ChangeLog)

[Download.](http://people.xmms2.org/~tru/esperanza/0.3/)

### Esperanza 0.2.2 (2006-12-01)

Early Christmas present, Esperanza 0.2.2 is released. It's just a accumulated features / bugfixes release. This release required a new XMMS2D (DrHouse).

[ChangeLog.](http://git.xmms2.org/xmms2/esperanza/tree/ChangeLog)

[Download.](http://people.xmms2.org/~tru/esperanza/0.2/)

### Esperanza 0.2.1 (2006-11-10)

Esperanza 0.2.1 is released. Just bugfixes and small additions. See the [ChangeLog.](http://git.xmms2.org/xmms2/esperanza/tree/ChangeLog) And download: [here](http://people.xmms2.org/~tru/esperanza/0.2/)

### Esperanza 0.2.0 (2006-11-07)

New version with a lot of [news](http://git.xmms2.org/xmms2/esperanza/tree/ChangeLog). Download [here](http://people.xmms2.org/~tru/esperanza/0.2/). Observe that it now requires Qt4.2.x

### Esperanza 0.1.1 (2006-11-01)

Missing files in 0.1 makes me release 0.1.1, same place as before.

### Esperanza 0.1 (2006-11-01)

0.1 is released today. You can download the release (source) here: <http://people.xmms2.org/~tru/esperanza/> and MacOSX binaries from the same URL. OBSERVE that this is not XMMS2, just the Esperanza client!

Install and build
-----------------

### Source

Releases can be found at <http://people.xmms2.org/~tru/esperanza/> and the latest devel can be found in [XMMS2 git tree](http://git.xmms2.org/xmms2/esperanza/). Take a look at the info about [[git usage|Client:Esperanza/Git Usage]] if you're new to git.

### Dependencies

-   XMMS2
    -   XMMS2 C++ bindings, which needs boost.
-   Qt 4.2 or newer
-   dns\_sd (bonjour) for mDNS support

### Build

Download tarball, extract it, run configure and then make. That should produce the binary.

For windows see here: [[Windows Build Instructions|Client:Esperanza/Windows Build Instructions]]

Bugtracker
----------

Report bugs and request features in the [XMMS2 bugtracker](http://bugs.xmms2.org/).
