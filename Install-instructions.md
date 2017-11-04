This page covers the process of installing XMMS2 from source code. You may also use [[binary packages|Download XMMS2#binary_packages]] if you want.

'**'Important note**: XMMS2 recently switched to using the [[Waf|Waf problems]] build system which is documented here. If you are using DrHouse or older please see [[old install instructions|Old install instructions]].

Obtaining the source
--------------------

Check the [[download|Download XMMS2]] page for information on how to obtain the XMMS2 source code.

Dependencies
------------

You will **need** the following things to build XMMS2.

-   [Python](http://www.python.org/) (&gt;=2.4.x)
-   [GLib](http://www.gtk.org/) (&gt;= 2.8.0)
-   [SQLite](http://www.sqlite.org) (&gt;=3.2.4) (will work for versions &lt; 3.2.4, but with poor performance and potential bugs)

If you are building XMMS2 on a binary distro, be sure to install -dev or -headers versions of these packages (if available). XMMS2 uses these headers to link to shared libraries on your system and will not build.

These libraries are **not needed** for building xmms2d itself, but will add extra functionality you might need. You will probably want MAD at the very least as without it, you can't play MP3s.

-   For xform plugins:
    -   [Curl](http://curl.haxx.se) (&gt;= 7.12.0) - For listening to streams over HTTP.
    -   [MAD](http://www.underbit.com/products/mad/) (Ubuntu and debian users will want libmad0-dev) - For listening to MPEG files (MPEG 1 & 2 layers I, II and III - includes MP3)
    -   [FAAD](http://www.audiocoding.com/) - For listening to AAC.
    -   [Vorbisfile](http://www.xiph.org) - For listening to Ogg Vorbis.
    -   [SIDplay2](http://sidplay2.sourceforge.net/) - For listening to SIDs.
    -   [reSID](http://www.geocities.com/SiliconValley/Lakes/5147/resid/) - For listening to SIDs.
    -   [libFLAC](http://flac.sourceforge.net/) - for FLAC support
    -   [libmodlpug](http://modplug-xmms.sourceforge.net/) - for fasttracker support
    -   [libmpcdec](http://musepack.net/) - for musepack support
    -   [libofa](http://www.musicip.com/dns/downloads.jsp) - for OFA fingerprinting support
    -   [libdiscid](http://musicbrainz.org/doc/libdiscid) and [libcdio](http://www.gnu.org/software/libcdio/) - for CDDA support
    -   [SAMBA](http://www.samba.org/) - for smbclient support
    -   [libmms](http://libmms.sf.net/) - for mms stream support
    -   [libgnomevfs](http://www.gnome.org/) - for ssh support
    -   [FFmpeg](http://ffmpeg.mplayerhq.hu/) - for wma and avcodec support
    -   [Jack](http://jack.sf.net/) - for JACK support
    -   [FFTW3](http://fftw.org/) and [libsamplerate](http://www.mega-nerd.com/SRC/) - for vocoder support
    -   [libxml2](http://xmlsoft.org/) - for XSPF and RSS (read: podcast)
    -   [libgme](http://code.google.com/p/game-music-emu/) - for Game Music support
-   For output plugins:
    -   [ALSA](http://www.alsa-project.org) - For ALSA output.
    -   [Jack](http://jackit.sourceforge.net) (try 0.100.0 if you have problems with other versions) - For Jack output.
    -   [Lib Audio Output](http://xiph.org/ao/) - For libao output.
    -   CoreAudio (MacOSX)
    -   Neuros library - for nms output
    -   [libshout](http://www.icecast.org) - for ices (icecast) output.

<!-- -->

-   For language bindings (required by some clients):
    -   [Cython](http://cython.org/) (&gt;= 0.15.1) - For python bindings. If your cython is older, it makes sense to use the pre-generated bindings instead.
    -   [Ruby](http://www.ruby-lang.org/) (&gt;= 1.8) - For Ruby bindings.
    -   [Perl](http://www.perl.org) (&gt;= 5.7.3) - For Perl bindings.
    -   [Boost signals](http://www.boost.org) (&gt;= 1.37, older versions work with gcc &lt; 4.4) - For C++ bindings.

As with the packages above, be sure to grab -dev or -headers packages if building on a binary distro!

Platform-specific notes
-----------------------

Some supported platforms may have variations on build requirements:

-   [[FreeBSD]]
-   [[OS_X|OS X]]
-   [[Windows]]
-   [[NetBSD]]

Configure
---------

`./waf configure`

Will configure your build. Interesting options:

-   --prefix <path> : tells waf to put the installation in path
-   --conf-prefix <path> : tells waf to append -I<path>/include and -L<path>/lib before trying to compile anything
-   --without-plugins <list> : disable all the plugins in list.
-   --nocache : rerun all configuration tests.
-   -p : show a useless but cool progress bar when building!

See ./waf --help for additional options.

Build
-----

`./waf build`

will build your copy of XMMS2. All objects and binaries will end up in \_build\_/.

Install
-------

`./waf install`

will install into <prefix>

Uninstall
---------

`./waf uninstall`

easy as 123.

See Also
--------

-   [[Download XMMS2]]
-   [[Using the application]]
-   [[List of common WAF problems|Waf problems]]

