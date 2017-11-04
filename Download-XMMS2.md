Linux
-----

#### Debian

`apt-get install xmms2`

The official XMMS2 Debian packages maintained by [[Florian Ragwitz|User:rafl]]. Several popular clients and plugins are available, as well:

`apt-cache search xmms2`

#### Ubuntu - Hardy Heron and following

`apt-get install xmms2`

#### Fedora

`yum install xmms2`

You may wish to enable rpmfusion, as it provides these addon packages which cannot be included in Fedora for legal reasons:

-   xmms2-avcodec - Plugin for avcodec supported formats
-   xmms2-faad - Plugin for aac and mp4 audio formats
-   xmms2-freeworld - Upstream provided plugins for xmms2 that cannot be included in Fedora
-   xmms2-mad - Plugin for mpeg Audio files
-   xmms2-mms - Plugin for mms audio streams
-   xmms2-mp4 - Plugin for mp4 audio

#### ALT Linux Sisyphus

Binary packages of XMMS2, as well as [[gxmms2|Client:gxmms2]] and [[nyello|Client:nyello]] are available from repository. To install, respectively:

`apt-get install xmms2`
`apt-get install gxmms2`
`apt-get install nyello`

#### CRUX

Rugek has a port repository with Xmms2 here: <http://rugek.dirtyhack.net/crux-ports/rugek.httpup>

#### Frugalware Linux

xmms2 and gxmms2 packages are available in the frugalware-current repository. To install :

`pacman-g2 -S xmms2`
`pacman-g2 -S gxmms2`

#### Arch Linux

Xmms2 is available in the *community* repository; various clients could be [found](http://aur.archlinux.org/packages.php?K=xmms2) in AUR.

#### Gentoo Linux

Lately ebuilds for XMMS2, [xmms2-scrobbler](http://xmms2.org/wiki/Client:XMMS2-Scrobbler) and [LXMmusic](http://xmms2.org/wiki/Client:LXMusic) were added to portage. To install:

`emerge xmms2`
`emerge xmms2-scrobbler`
`emerge lxmusic`

As XMMS2 has a lot of USE-flags, you would want first to check them (and dependencies according to them), so you can set them before installation:

`equery u xmms2`
`equery g xmms2`

For more clients you would need to [check](http://gpo.zugaina.org/Search?search=xmms2) custom overlays, but instead of adding them i would suggest just using ebuild for specific client you want.

Windows
-------

**THESE ARE UNOFFICIAL BUILDS, IT'S RECOMMENDED TO BUILD FROM SOURCE**

Getting XMMS2 to build/run on Windows is mostly working, but not all features of XMMS2 are currently available on Windows, and some plugins are missing/broken. Also note that these packages have not been thoroughly tested by the XMMS2 team. See also: [[Windows]].

-   [Download](http://xmms2.org/~puzzles/win32/XMMS2-DrJekyll.7z)
    -   With [[Esperanza|Client:Esperanza]] and [installer](http://xmms2.org/~puzzles/win32/).
    -   You will need the free [7-zip](http://www.7-zip.org/) utility to extract .7z files.
    -   See the [plugin list](http://xmms2.org/~puzzles/win32/plugin_list.txt) for a full list of what's supported.
    -   Ruby, Python, and C++ bindings.
-   <http://www.schrijnen.nl/auke/>
    -   With [[Esperanza|Client:Esperanza]]
    -   With [[ET]]
    -   And [[DirectSound|Component:DirectSound]]

Mac OS X
--------

#### MacPorts

xmms2 is included in [MacPorts](https://www.macports.org). To install:

`sudo port install xmms2`

To see which optional features are available:

`port variants xmms2`

If the MacPorts port of xmms2 is out of date or needs to be enhanced in some way, please [file a ticket in the MacPorts issue tracker](https://guide.macports.org/chunked/project.html).

#### Build from source

If you prefer, you can install xmms2's dependencies, and then download the xmms2 source and configure it manually:

`./waf configure --prefix=/opt/xmms2 --conf-prefix=/opt/xmms2 --nocache`

And then:

`./waf build && ./waf install`

BSD
---

#### FreeBSD

xmms2 is now included in the FreeBSD ports tree. It can be found in audio/xmms2.

#### NetBSD

A xmms2 pkgsrc package for NetBSD and other operating systems supported by pkgsrc is available at <http://pkgsrc-wip.sourceforge.net/>.

Source
------

**Note**: you should read the [[Install instructions]] page as well.

-   Look at our sourceforge page for releases: <http://sf.net/projects/xmms2>
-   The GIT repository (with snapshots) is viewable at: <http://git.xmms2.org>

About the GIT repository:

-   You would usually want code from the *xmms2-stable.git* tree. The latest (possibly unstable and buggy) code is in the *xmms2-devel.git* tree.
-   If you have problems using snapshot tarballs, check the [[FAQ]] (e.g. *[[Snapshot tarball full of random files and things about paxheader|FAQ#snapshot_tarball_full_of_random_files_and_things_about_.27paxheader.27]]*) and your relevant [[platform|:Category:Platforms]] page.

