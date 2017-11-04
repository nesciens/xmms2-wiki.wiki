[[File:Client-Promoe.png|alt=Client-Promoe.png]]

-   Author: Thomas Frauendorfer, Tobias Rundström, Daniel Svensson
-   Latest version: 0.1.1
-   Homepage: [git.xmms2.org](http://git.xmms2.org)
-   Development language: C++
-   User interface: Qt4
-   Screenshots: None

Intro
-----

Winamp classic clone.

Install and build
-----------------

### Source

There is an official release: [Promoe 0.1.1](http://home.in.tum.de/~frauendo/promoe-0.1.1.tar.gz)

The source can be found at the [XMMS2 git tree](http://git.xmms2.org/). You can get the latest snapshot from the [Promoe git tree](http://git.xmms2.org/?p=promoe.git;a=summary).

### Dependencies

-   XMMS2
    -   XMMS2 C++ bindings, which needs boost.
-   Qt 4.2 or newer

### Configuration

Promoe can be configured to use Winamp Classic skins. Skins are toggled within the 'Theme settings' menu feature.
To install new skins:

-   Go to the directory /home/\*\*user\*\*/.config/xmms2/clients/
    -   (If using a file browser, you may need to adjust the settings so that hidden files are shown.

<!-- -->

-   Create a new folder called 'promoe' and an additional folder within ../promoe/ called 'skins'.
    -   Any new skins can now be extracted into their own respective folders within /home/\*\*user\*\*/.config/xmms2/clients/promoe/skins/

Bugtracker
----------

Report bugs and request features in the [XMMS2 bugtracker](http://bugs.xmms2.org/). Please file bugs under project "Client - Promoe".
