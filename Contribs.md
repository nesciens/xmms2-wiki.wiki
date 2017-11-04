Scripts and other miscellaneous contributions to XMMS2. If you think you have something useful which could be put on this list, feel free to add the appropriate details here, or [[contact|About#contact_info]] the XMMS2 team.

XPLAY
-----

-   Submitted by: Thomas Keck
-   More info: Read the source :-) (pure bash)
-   Files: <http://websvn.xapek.org/svn/storm/xplay>

Search and play song with agrep

Init scripts
------------

-   Submitted by: Martijn Ras
-   More info: [Bug \#249](http://bugs.xmms2.xmms.se/view.php?id=249)
-   Files:
    -   [~~xmms2d~~](http://xmms2.xmms.se/contrib/files/xmms2d)
    -   [~~xmms2-initscript-gentoo~~](http://xmms2.xmms.se/contrib/files/xmms2-initscript-gentoo)
    -   [~~xmms2-initscript-gentoo.conf~~](http://xmms2.xmms.se/contrib/files/xmms2-initscript-gentoo.conf)

~~I wrote an initscript to start xmms2d at runtime and control it through the default chkconfig/service mechanism on \*NIX systems.~~ The files contributed don't work with more recent releases of XMMS2 - if you'd like to help resolve this, visit <mantis>249</mantis>.

BSD init scripts
----------------

-   Submitted by: Alexander Botero-Lowry
-   More info: See README within the package
-   Files:
    -   [xmms2-bsd.rc.d.tar.gz](http://xmms2.xmms.se/contrib/files/xmms2-bsd.rc.d.tar.gz)

FreeBSD and NetBSD rc.d scripts

Play-Pause toggle client
------------------------

-   Submitted by: Vinícius Dias dos Santos
-   More info: CLI: $ xmms2 toggleplay
-   Files:
    -   [play-pause.py](http://xmms2.xmms.se/contrib/files/play-pause.py)

Request for play/pause action whereas:

-   will play if current state is stopped or paused
-   will pause if current state is playing.

Good for using in hotkeys(specially if you have a multimedia keyboard ;) )

Play-Pause toggle client (C)
----------------------------

-   Submitted by: Dean Scarff
-   More info: An alternative to the python script by Vinícius Dias dos Santos, for those who do not have/want python
-   Files:
    -   [xmms2-pp.c](http://scarff.id.au/file/xmms2-pp.c)

Pauses playback if xmms2 is currently playing, otherwise starts playback

Gnome metacity multimedia keyboard shortcuts
--------------------------------------------

-   Submitted by: Tobias Bengtsson
-   More info: None
-   Files: None

Gnome metacity multimedia keyboard shortcuts:

-   Open gconf-editor and edit keys for /apps/metacity/keybinding\_commands/ to xmms2 play (or the above script), next, prev etc. keys you may have on your keyboard.
-   Edit /apps/metacity/global\_keybindings/, for example run\_command\_1 = XF86AudioPlay, run\_command\_2=XF86AudioNext, run\_command\_3=XF86AudioPrev etc.

XChat2 info script
------------------

-   Submitted by: [[Sham Chukoury|User:Sham Chukoury]]
-   More info: <http://eleusis.f2o.org/projects/xmms2/>
-   Files:
    -   [xmms2-indirect.tar.bz2](http://eleusis.f2o.org/projects/xmms2/xmms2-indirect.tar.bz2)

XChat 2 python script that displays the title and artist of the currently playing song. Supports querying of xmms2 daemons running on different IPC paths.

Bash tab completion for the xmms2 client
----------------------------------------

-   Submitted by: Rémi Vanicat
-   More info: <http://aspellfr.free.fr/xmms2/>
-   Files:
    -   [xmms2\_completion](http://aspellfr.free.fr/xmms2/xmms2_completion)

A bash script for tab completion in the shell. Once you have source it into bash use TAB to complete what your are typing. Original ideas from [[Bash tab completion for the CLI|Client:Bash tab completion for the CLI]]

Daemon updating Gajim status on XMMS2 events
--------------------------------------------

-   Submitted by: Bart Kreska
-   More info: For more information see man page
-   Files:
    -   [xmms2-gajim-status](http://www.smlw.pl/~wytnijto/projects/xmms/)

Simple daemon written in Python that updates status message in Gajim each time XMMS2 changes its state (ie. jumps to another track). Status message may look like this: **Now listening: Rolling Stones, It's Only Rock 'n Roll** but the format is highly customizable.

Medialib cleaner
----------------

-   Submitted by: Sham Chukoury
-   More info:
-   Files:
    -   [xmms2-clean-mlib.py](http://xmms2.xmms.se/contrib/files/xmms2-clean-mlib.py)

Simple script to remove items marked as 'unavailable' in the medialib (which can include things like JPEG and text files).

Medialib updater
----------------

-   Submitted by: Sebastian Sareyko
-   More info:
-   Files:
    -   [xmms2-mlib-update.py](http://nooms.de/media/xmms2-mlib-update.py)

A python script that removes unavailable media from the Media Library and that adds newly found stuff that has not yet been added.

xmms2\_random\_album
--------------------

-   Submitted by: ashtophet
-   More info:
-   Files:
    -   [xmms2\_random\_album.sh](http://www.ashtophet.org/scripts/xmms2_random_album-1.3.sh) [screenshot01](http://img264.imageshack.us/img264/1149/xmms2randomalbum01fu9.png) [screenshot02](http://img115.imageshack.us/img115/7356/xmms2randomalbum02km5.png)

Quick shell script to add a random album to a dedicated playlist. It will be obsolete when random album playback is available natively (using collection advanced features). If you use it, find annoyances, improvements, suggestions... please, contact me (mail is at source).

xmms2rnd
--------

-   Submitted by: ashtophet
-   More info: Tested here ("it works for me (tm)") for its really simply usage: xmms2rnd "Artist". Read the source.
-   Files:
    -   [xmms2rnd.sh](http://www.ashtophet.org/scripts/xmms2rnd-1.3.sh)

Shell script based on xmms2\_random\_album to add a random album from selected (1st arg.) artist.

xmms2lyrics
-----------

-   Submitted by: ashtophet
-   More info:
-   Files:
    -   [xmms2lyrics.sh](http://www.ashtophet.org/scripts/xmms2lyrics-1.3.sh)

Very simple shell script to fetch current xmms2 song lyrics (w3m) and show them (w3m) using google's(tm) "feeling lucky" feature. Based on mpdlyrics.

xmms2wiki
---------

-   Submitted by: ashtophet
-   More info:
-   Files:
    -   [xmms2wiki.sh](http://www.ashtophet.org/scripts/xmms2wiki-1.2.sh)

Very simple shell script to fetch wikipedia article on current xmms2 playing song and show it using w3m. Based on mpdwiki.

Fvwm menu
---------

-   Submitted by: ashtophet
-   More info:
-   Files:
    -   [config](http://www.ashtophet.org/screenshots.html)

Simple fvwm2 menu to control xmms2. Based on univac's fvwm config.

xmms2 (and conky) extra tags patch
----------------------------------

-   Submitted by: ashtophet
-   More info: It also includes a conky patch to be able to use those tags on your conkyrc (i.e. $xmms2\_opus, $xmms2\_performer, etc.). Applies cleanly against xmms2 0.7 "DrNo" and latest stable conky (Aug. 09). It patches flac.c, vorbis\_common/common.c and xmms\_medialib.h. Under the "It Works For Me, Use It At Your Own Risk(TM)" motto.
-   Files:
    -   [patches](http://www.ashtophet.org/patches.html)

I've found myself switching back to QuodLibet to get proper info from my tagged classical music files. Last weeks I've been using a small patch which adds six custom tags (performer, composer, conductor, opus, part and originaldate). Until it's elegantly solved by xmms2 developers, and hoping that someone may find it [useful](http://article.gmane.org/gmane.comp.multimedia.xmms2.devel/1069), I've decided to post it here shamelessly.

WeeChat script
--------------

-   Submitted by: Konstantin Merenkov
-   More info:
-   Files:
    -   [xmms2.pl](http://weechat.flashtux.org/scripts/xmms2.pl)

Print currently playing track (format is configurable) in xmms2 to a channel or private buffer in WeeChat IRC client.

xmms2find & xmms2-new\_files
----------------------------

-   Submitted by: basic ormolu
-   More info:
-   Files:
    -   [xmms2find.py](http://endymion.beevomit.org/xmms2find.py) [xmms2-new\_files.py](http://endymion.beevomit.org/xmms2-new_files.py)

Taken (back) from a script I found on mpd's wiki, xmms2find lets you search your playlist. xmms2-new\_files shows you files you've added to the mlib in the past week so you can add them to your playlist.
