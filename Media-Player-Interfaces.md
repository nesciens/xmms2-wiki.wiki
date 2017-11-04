[[File:Mpris.png|alt=Mpris.png]]

This page is an attempt at bringing together information about various works in progress to produce a common media player control interface. Note that in the context of this page, *interface* refers to interface in the sense of an API, not an interface through which a user interacts with a program.

**<span style="color: red; font-weight: bold"> Note about the mailing list mpris at videolan dot org:</span> It should be an as *LOW* traffic list as possible and used only to coordinate the work, and when developers disagree on a part of the spec. Otherwise, please use this wiki page.**

Background
==========

Overview
--------

In August 2005, Milosz Derezynski (deadchip) and Frederic Fondriest (ciberfred) were working on defining an interface for remotely controlling BMPx (as opposed to using the BMPx GUI) over DBUS:

<ciberfred>` hey deadchip , one things i'm currently thinking, we could do`
`something with dbus to uniformize call functions, so each player could share`
`same 'dbus-commands'`
`<~deadchip> ah`
`<~deadchip> yeah`
`<~deadchip> that would be a very good idea`
<ciberfred>` it could be better to let user choose the daemon they wants :)`
<ciberfred>` like xmms2, bmpx, or lamip or well mpd or others`
`<~deadchip> yeah`
`<~deadchip> that is really good`
<ciberfred>` so binaries commands audio could send informations from user`
`to theses daemons without need to re-code somethings different but similare for`
`another audio player`

Thus [MPRIS](http://bmpx.beep-media-player.org/site/MPRIS_Interfacing_Specification) (Media Player Remote Interface Specification) was born - a fairly generic interface with commands that could be applied to control a wide range of media players. However, even though the phrase 'Media Player' is present in MPRIS, the specification was developed with the assumption that it would be applied to audio players.

### About MPRIS

-   Defines commands for controlling a media player (play, pause, stop, etc).
-   Defines signals that notify clients of certain events on the media player.
-   Does NOT define audio or video data streaming protocols.
    -   That is, a client can't request audio or video stream data over MPRIS

### Chalyx

Meanwhile, [[Sham Chukoury|User:Sham Chukoury]] (eleusis) was working on an XMMS2 client named HaX (now known as [[Chalyx|Client:Chalyx]]). At some point, he decided it would be a great idea to be able to have a single client that could control multiple players, such as XMMS2, MPD and maybe even BMPx. So he made an [[API comparison table|Media Player Interfaces/Chalyx API Comparison]].

Most of the actions defined in the table were eventually defined in the [Service](http://git.xmms2.org/xmms2/chalyx-eleusis/log/src/Chalyx/services/service.py) abstract class in Chalyx (and subsequently [XMMS2](http://git.xmms2.org/xmms2/chalyx-eleusis/log/src/Chalyx/services/xmms2.py) and [MPD](http://git.xmms2.org/xmms2/chalyx-eleusis/log/src/Chalyx/services/mpd.py) service modules were developed). As such, any client that uses the Chalyx library (such as [Kjell](http://git.xmms2.org/xmms2/kjell/) and [[Insanity|Client:Insanity]]) is able to control both XMMS2 and MPD. The design of Chalyx permits the development of additional 'service' modules to allow clients to control other music player backends.

### VLC

Fast forward to November 2006 and Rafaël Carré from the VLC project decided to implement a DBUS control interface for VLC. He discovered MPRIS and decided to adapt it to his needs. Rafaël also decided to mail other media player projects to revive the spirit of MPRIS, and all hell broke loose across 10 different mailing lists. Then, Mirsal Ennaime tried to bring the project back from the grave, with Rafaël Carré and BMPx developers.

Current
-------

#### Discussion

Discussion was proceeding on the [vlc-devel](http://developers.videolan.org/lists.html) mailing list. (see specific thread linked [below](#see_also)) Milosz has proposed to set up an mpris-devel mailing list hosted by BMPx. A dedicated mpris at videolan.org mailing list is set up, it should be an as *LOW* traffic list as possible and used only to coordinate the work and when developpers disagree on a part of the spec. Otherwise, please use this wiki page.

DBUS
----

#### Advantages

-   Widespread

#### Disadvantages

-   Doesn't work well over TCP? (e.g. compare with MPD's & XMMS2's support for tcp sockets)

Projects involved
-----------------

### [XMMS2](http://xmms2.xmms2.org)

For XMMS2, a proxy could be developed to translate between DBUS and XMMS2's own [[IPC mechanism|Design of XMMS2#middleware]]. ([[Anders|User:Anders Waldenborg]] may have already done some work on this)

### [BMPx](http://bmpx.beep-media-player.org)

### [VLC](http://www.videolan.org/vlc)

### [Amarok](http://amarok.kde.org)

### [Audacious](http://audacious-media-player.org)

### [Dragon player](http://dragonplayer.org/)

### [Exaile](http://www.exaile.org/)

[[API Comparison|Media Player Interfaces/API Comparison]]
---------------------------------------------------------

-   [[Playback|Media Player Interfaces/API Comparison#playback_control]]
-   [[Playlist|Media Player Interfaces/API Comparison#playlist_control]]
-   [[Current information|Media Player Interfaces/API Comparison#current_information]]
-   [[Configuration|Media Player Interfaces/API Comparison#configuration_control]]
-   [[Library|Media Player Interfaces/API Comparison#library_control]]
-   [[Session|Media Player Interfaces/API Comparison#session_control]]
-   [[Signals|Media Player Interfaces/API Comparison#signals]]
-   [[I/O|Media Player Interfaces/API Comparison##i.2fo_control]]
-   [[Output|Media Player Interfaces/API Comparison#output_control]]
-   [[Binary data storage|Media Player Interfaces/API Comparison#binary_data_storage]]
-   [[Other|Media Player Interfaces/API Comparison#other]]

The spec
========

[[MPRIS]]

See Also
========

-   [MPRIS](http://bmpx.beep-media-player.org/site/MPRIS_Interfacing_Specification)
-   [VLC DBUS Spec](http://wiki.videolan.org/index.php/DBus-spec) based on MPRIS
-   [Proposal for a common D-Bus interface for media players](http://thread.gmane.org/gmane.comp.video.videolan.vlc.devel/26649) thread
-   [[Talk:Media Player Interfaces]]
-   [Ruby MPRIS client Gem](http://mpris.rubyforge.org/)
-   [mpDris, a MPD-to-MPRIS gateway](http://mpd.wikia.com/wiki/Client:MpDris)
-   [mpris-remote, a command line utility to interact with MPRIS-compatible players](http://incise.org/mpris-remote.html)
-   [Corn, a music daemon that uses DBUS (and mostly MPRIS) as its sole interface](http://incise.org/corn.html)

