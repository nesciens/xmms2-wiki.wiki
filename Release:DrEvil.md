Release Notes
-------------

Winter in Chile, tropical heat in Europe; wherever you are this new release comes as a cool breeze. The XMMS2 Team is happy to announce the release of **DrEvil**. This monster of a release will bring the much expected [[Transforms]] concept and might crash your computer a few times due to the extensive changes. Please be aware that this should be considered as less stable then [[DrDoolittle]], so please use this release to help us find bugs in Transforms and port your plugins to the new API. Also this release fixes a lot of the problems that were around with the older architecture, like gapless playback, FLACs getting played by the MAD plugin and so on.

Another major addition in DrEvil is the new C++ bindings, mostly contributed by Jonne "Eclipser" Lehtinen, with the help of [[Sébastien Cevey (theefer)|User:Sébastien Cevey]]. They now present a very elegant interface to write clients in C++, using the boost library and wrappers of all clientlib data structures. Please help us find bugs there as well by porting C++ clients to the new API and reporting problems!

We are now aiming for the next release which will include some of the [[Summer of Code|GSoC:2006]] students' contributions.

### Upgrading

Your medialib is again removed. Sorry.

### Noteworthy changes

The biggest change is of course the addition of [[Transforms]].

#### Feature additions

Transforms adds as the biggest feature in DrEvil.

The new C++ bindings are the second major addition to this release.

#### Bug fixes

Most of the bugs fixed in this cycle is related to Transforms.

### New platforms

No new platforms have been added to DrEvil

### Notes to client authors

-   Bug <mantis>762</mantis> - Removed views from medialib.
-   Bug <mantis>850</mantis> - Removed the Log table from medialib.
-   Bug <mantis>781</mantis> - When a client edits mlib-entries the mlib\_entry\_changed\_broadcast is now called.
-   Bug <mantis>741</mantis> - 'plugin/\*' is now the default source preference (instead of 'server').

### Notes to plugin authors

The API is totally new when it comes to decoding / transport and effect plugins. This is unified in the xforms API. Your plugins need to be ported.

### Full ChangeLog

**Alexander Botero-Lowry**

-   Bug <mantis>665</mantis> - Updated manpages.
-   Bug <mantis>774</mantis> - Manpage for the xmms2-et program

**Anders Gustafsson**

-   Bug <mantis>144</mantis> - xform plugins
-   Bug <mantis>733</mantis> - Use new plugin api.
-   Bug <mantis>733</mantis> - Disable plugins not ported yet.
-   Bug <mantis>733</mantis> - Fix shutdown of new plugin api.
-   Bug <mantis>757</mantis> - Buffer in output.c
-   Bug <mantis>815</mantis> - Implement seeking in eq.
-   Bug <mantis>831</mantis> - Allow metadata to be set after init in xform plugins.
-   Bug <mantis>833</mantis> - Support arguments in url (not implemented in clientlib yet)
-   Bug <mantis>740</mantis> - Fix wildcard handling in source preference in python bindings.
-   Bug <mantis>741</mantis> - Put plugins/\* in default source preference.
-   Bug <mantis>737</mantis> - Include correct file in sdl-vis.
-   Bug <mantis>744</mantis> - Kill xmms\_audio\_format\_t
-   Bug <mantis>750</mantis> - Do xmms\_medialib\_entry\_cleanup in xmms\_xform\_metadata\_collect.
-   Bug <mantis>758</mantis> - Start cleaning up output.c
-   Bug <mantis>758</mantis> - Move api\_mutex to outputplugin.c
-   Bug <mantis>758</mantis> - White space cleanups.
-   Bug <mantis>759</mantis> - Reenable id3v1 in mad.
-   Bug <mantis>760</mantis> - Fix seeking in id3v2 plugin.
-   Bug <mantis>620</mantis> - Remove some more uses of XMMS\_OS\_\*
-   Bug <mantis>771</mantis> - Seeking in vorbis.
-   Bug <mantis>631</mantis> - Redo xing+crc fix that got lost in xforms conversion.
-   Bug <mantis>795</mantis> - Handle unsync-flag in id3v2 tags.
-   Bug <mantis>822</mantis> - Filler shouldn't go to running state if killed in stopped state.
-   Bug <mantis>830</mantis> - Fix race on filler buffer in output. (simplify locking too)
-   Bug <mantis>792</mantis> - Send medialib\_entry\_changed broadcasts correctly.
-   Bug <mantis>792</mantis> - Remove bad xmmsc\_result\_unref in broadcast handler, causing broadcast not to be called anymore.
-   Bug <mantis>840</mantis> - Remove the numerous amount of references to mad in id3v2 plugin.
-   Bug <mantis>840</mantis> - Minor whitespace cleanups in id3v2.

**Daniel Kamiński**

-   Bug <mantis>734</mantis> - Add "mlib remove" command in cli.

**Daniel Svensson**

-   Bug <mantis>144</mantis> - Update plugins
-   Bug <mantis>327</mantis> - Hide stderr when running configuration tools.
-   Bug <mantis>735</mantis> - Actually use xmms\_plugin\_type\_t
-   Bug <mantis>114</mantis> - Include MMS transform plugin which uses libmms library.

**Georg Schild**

-   Bug <mantis>720</mantis> - javabindings codecleanups
-   Bug <mantis>724</mantis> - Improve java bindings.
-   Bug <mantis>752</mantis> - Make javabindings build with gcc 2.95
-   Bug <mantis>766</mantis> - JMain needs xmmsc\_io\_disconnect() when spinning down
-   Bug <mantis>776</mantis> - Fix license on some files in java bindings.
-   Bug <mantis>777</mantis> - Fix java coding style.
-   Bug <mantis>778</mantis> - Fix parameter for pluginList\*() in Xmms2.java to follow
-   Bug <mantis>810</mantis> - Improve javabindings (old and new). JMain works better now and Xmms2Backoffice uses wait/notify for locking

**Jonas Berlin**

-   Bug <mantis>144</mantis> - Update curl to xforms API.
-   Bug <mantis>800</mantis> - Throw away peek buffer only when seek succeeds.
-   Bug <mantis>756</mantis> - Round duration correctly in cli.
-   Bug <mantis>772</mantis> - Reimplement seeking in wave plugin.
-   Bug <mantis>806</mantis> - Make id3v2 & nulstripper seek functions return correct value.
-   Bug <mantis>804</mantis> - Fix seeking of mp3 in wave.

**Jonne Lehtinen**

-   Bug <mantis>745</mantis> - xmmsc\_medialib\_remove\_entry should take uint32\_t instead of int32\_t

**Juho Vähä-Herttua**

-   Bug <mantis>144</mantis> - Update plugins
-   Bug <mantis>784</mantis> - Gapless playback of Nero encoded AAC files.
-   Bug <mantis>815</mantis> - Replace the old equalizer with a new one from EQU project.
-   Bug <mantis>115</mantis> - Include ASF/WMA transform plugin which uses ffmpeg library.
-   Bug <mantis>769</mantis> - Fix ringbuf bug causing underrun loops on eos.
-   Bug <mantis>829</mantis> - Make equalizer plugin check for enabled config value.
-   Bug <mantis>678</mantis> - Glibify time() call in mediainfo.c.
-   Bug <mantis>832</mantis> - Fix pkgconfig value of WMA to be correct.

**Pauli Virtanen**

-   Bug <mantis>725</mantis> - Wrapper for xmmsc\_medialib\_playlist\_list in Python bindings

**Sebastien Cevey**

-   Bug <mantis>755</mantis> - Change xmmsc\_result\_source\_preference\_set to take char\*\*

**Tilman Sauerbeck**

-   Bug <mantis>144</mantis> - Updated plugins
-   Bug <mantis>834</mantis> - Added Xmms::VERSION.
-   Bug <mantis>721</mantis> - Properly evaluate the dict in handle\_config().
-   Bug <mantis>722</mantis> - Use xmms\_ipc\_msg\_put\_uint32() to store the unsigned int new\_pos in xmmsc\_playlist\_move() instead \_put\_int32().
-   Bug <mantis>723</mantis> - Don't enforce that XMMS\_PATH is set.
-   Bug <mantis>653</mantis> - Wrap xmmsc\_medialib\_playlist\_list() in the Ruby bindings.
-   Bug <mantis>736</mantis> - Support MP3 data in wave files.
-   Bug <mantis>754</mantis> - Fixed propdict handling.
-   Bug <mantis>767</mantis> - Temporary fix. atm, only the first xform in the chain doesn't have a plugin set, so we gather meta data from all the xforms but the first one.
-   Bug <mantis>768</mantis> - Added nulstripper transform.
-   Bug <mantis>770</mantis> - Ported effect stuff to transforms. Replaygain only atm.
-   Bug <mantis>779</mantis> - Use peek instead of reads in nulstripper so we can get rid of the seek call.
-   Bug <mantis>780</mantis> - Cleaned up compute\_gain() calls.
-   Bug <mantis>785</mantis> - Spelling fixes.
-   Bug <mantis>809</mantis> - Read replaygain tags for FLACs. Note that only 'modern' style rp tags are read. I don't know whether FLAC wrote 'old' style tags at a point.
-   Bug <mantis>808</mantis> - Unbreak FLAC tags.
-   Bug <mantis>811</mantis> - Unbreak xmms\_output\_volume\_get().
-   Bug <mantis>773</mantis> - Only store id3v1 tags when the metadata property hasn't been set before (ie when there's no equivalent id3v2 tag). Not configurable yet.
-   Bug <mantis>653</mantis> - Add xmmsc\_configval\_register() to the Ruby bindings.
-   Bug <mantis>812</mantis> - Check arguments in xmmsc\_\*.
-   Bug <mantis>813</mantis> - Ignore seek requests for +0/-0 seconds. Also improved argument handling.
-   Bug <mantis>814</mantis> - Read "comment" tags for Vorbis and FLAC files.
-   Bug <mantis>816</mantis> - Don't do the utf8-to-locale conversion for data that will be g\_print()'ed, because it will handle the conversion itself.

**Tobias Rundstrom**

-   Bug <mantis>114</mantis> - Update plugins
-   Bug <mantis>761</mantis> - Make log function include <file:row>
-   Bug <mantis>840</mantis> - Cleanup id3v2 plugin, remove all refrences to mad
-   Bug <mantis>730</mantis> - Fix compilation flags for mDNS/dns\_sd
-   Bug <mantis>739</mantis> - C89 fixes.
-   Bug <mantis>762</mantis> - Remove views from medialib.
-   Bug <mantis>781</mantis> - When a client edits mlib-entries the mlib\_entry\_changed\_broadcast is now called

