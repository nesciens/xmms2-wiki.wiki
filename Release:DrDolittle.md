Release Notes
-------------

Holy handgranates! It's release time again! Much earlier than expected and much cooler than the critics claim! XMMS2 Team announces [[Dr. Doolittle|Release:DrDolittle]]. This release is forged by the wormholes of Stargate, Swedish schlager music, Chilean beaches and a lament for a loved one. DrDoolittle is a minor-feature-addition and bug-fix release instead of the expected major-break-the-world release. We decided that enough critical fixes and small features were available to make a release. You can watch the new [[Roadmap]] in order to see what's going on with future releases.

Note that some of the API calls have been changed in this release (details in [[full release notes|Release:DrDolittle#full_changelog]]) and clients need to be upgraded. The API breaking will (hopefully) stop when Dr. releases end.

XMMS2 Team would like to thank everyone involved in this release, your efforts are appreciated as always.

### Upgrading

Due to significant changes to the SQLite schema the medialib will (once again) be totaly removed if you upgrade. Tilman provided a [ruby script](http://people.xmms2.org/~tilman/playlist-import.rb) for moving your old medialib into the new one.

### Noteworthy changes

#### Feature additions

This release will feature a [[mDNS|MDNS]] agent (Bug <mantis>455</mantis>) that will allow you to announce the availability of xmms2 servers on your local network. Client authors are suggested to implement browsing capabillities into their code.

The kind guys at X4X (http://x4x.sf.net) supplied XMMS2 clientlib with Java bindings Bug <mantis>198</mantis>. They are now shipped with the default distribution.

One of the old wishlist bugs has been the abillity to make xmms2d to listen to mulitple sockets Bug <mantis>644</mantis>. This has been implemented by Karsten Krispin. Just semicolon separate the paths in the config and you are ready to go.

Major speedups has been done for the Medialib (Bug <mantis>662</mantis>), especially when importing songs to the Medialib. Please always use xmmsc\_medialib\_import\_path() when mass-adding files, cli command is "xmms2 mlib addpath". Also feedback from sqlite-users mail list was incorporated during RC phase (Bug <mantis>716</mantis>). Thanks to Dr. Richard Hipp and others.

#### Bug fixes

The following bugs has been flaged as important and fixed.

Bug <mantis>631</mantis> and Bug <mantis>681</mantis> fixes two serious misses in the MAD plugin. 631 made some VBR mp3s to have wrong duration and 681 could make xmms2d crash when calculating the duration of errenous mp3s.

Bug <mantis>688</mantis> - Has been a problem for some time. The mixer events from ALSA wasn't handled properly. This would remove the problems with setting volume in ALSA. The problem was with ALSA documentation and a bugreport has been filed to the alsa team.

Bug <mantis>655</mantis> Fixes a common crash in the volume broadcast.

Also this additional bugs where found in the RC testing phase:

-   Bug <mantis>695</mantis> - Fix race when seeking in vorbis.
-   Bug <mantis>696</mantis> - Update jack plugin to new Volume API
-   Bug <mantis>699</mantis> - Make sure xmms\_output\_open() unlocks the API mutex.
-   Bug <mantis>703</mantis> - Make sure that we check return value of snd\_pcm\_open() in ALSA plugin
-   Bug <mantis>710</mantis> - Make OSS format probing work in all cases.
-   Bug <mantis>711</mantis> - Return NULL instead of assert in volume\_get

### New platforms

No new platforms has been added to DrDoolittle

### Notes to client authors

One function call was renamed: xmmsc\_main\_status is now called xmmsc\_main\_stats. See bug Bug <mantis>652</mantis> for details.

Heaps of new functions was wrapped in Ruby bindings:

-   Bug <mantis>653</mantis> - Wrap xmmsc\_configval\_list() in the Ruby bindings.
-   Bug <mantis>653</mantis> - Wrap xmmsc\_medialib\_playlist\_remove() in the Ruby bindings.
-   Bug <mantis>682</mantis> - The argument to Xmms::Client\#plugin\_list is optional now.
-   Bug <mantis>653</mantis> - Wrap xmmsc\_medialib\_get\_id() in the Ruby bindings

A new function was also added:

-   Bug <mantis>630</mantis> - Added a medialib\_entry\_add signal.

And the config functions changed behaviour:

-   Bug <mantis>664</mantis> - broadcast\_configval\_changed now uses the config property's key as the dict entry's key and the config property's value as the dict entry's value.
-   Bug <mantis>669</mantis> - xmmsc\_configval\_list() now returns a dict that contains the config property's names and values instead of a list of names.

The following database properties was renamed:

-   Bug <mantis>684</mantis> - Log.value is now named Log.percent.

### Notes to plugin authors

The only change that affects plugin authors is the split of name and version in xmms\_plugin\_new() see bug Bug <mantis>650</mantis>.

### Full ChangeLog

**Alexander Botero-Lowry**

-   Bug <mantis>630</mantis> - Added a medialib\_entry\_add signal.
-   Bug <mantis>641</mantis> - property\_remove method

**Anders Gustafsson**

-   Bug <mantis>695</mantis> - Fix race when seeking in vorbis.

**Chris Morgan**

-   Bug <mantis>696</mantis> - Update jack plugin to new Volume API

**Daniel Chokola**

-   Bug <mantis>649</mantis> - Add plugin\_list to ruby bindings
-   Bug <mantis>655</mantis> - Fix crash in volume broadcast
-   Bug <mantis>664</mantis> - broadcast\_configval\_changed now uses the config property's key as the dict entry's key and the config property's value as the dict entry's value.
-   Bug <mantis>650</mantis> - Split plugin "name" string and add plugin versioning
-   Bug <mantis>653</mantis> - Ruby:: add bindings for xmmsc\_main\_stats
-   Bug <mantis>653</mantis> - Wrap xmmsc\_io\_need\_out\_set\_callback() in the Ruby bindings.
-   Bug <mantis>669</mantis> - xmmsc\_configval\_list() now returns a dict that contains the config property's names and values instead of a list of names.
-   Bug <mantis>635</mantis> - Ruby 1.9 dectection.
-   Bug <mantis>648</mantis> - Fix error message.
-   Bug <mantis>672</mantis> - Tweak Ruby module/class names.

**Karsten Krispin**

-   Bug <mantis>644</mantis> - Add multiple socket support for xmms2d

**Georg Schild**

-   Bug <mantis>198</mantis> - Java bindings.

**Sebastien Cevey**

-   Bug <mantis>616</mantis> - format\_pretty\_list in cli should check $COLUMNS
-   Bug <mantis>654</mantis> - Support for \* wildcard in sources

**Tilman Sauerbeck**

-   Bug <mantis>637</mantis> - Added result typification.
-   Bug <mantis>630</mantis> - Unsuckify the Ruby method.
-   Bug <mantis>672</mantis> - Update the sample script, too.
-   Bug <mantis>653</mantis> - Wrap xmmsc\_configval\_list() in the Ruby bindings.
-   Bug <mantis>653</mantis> - Wrap xmmsc\_medialib\_playlist\_remove() in the Ruby bindings.
-   Bug <mantis>682</mantis> - The argument to Xmms::Client\#plugin\_list is optional now.
-   Bug <mantis>685</mantis> - Unbreak xmmsc\_configval\_list(). The bug was introduced by the patch for bug 669.
-   Bug <mantis>687</mantis> - Fixed the converter.c builder.
-   Bug <mantis>685</mantis> - Fix bad memory usage in xmms\_config\_property\_register().
-   Bug <mantis>653</mantis> - Wrap xmmsc\_medialib\_get\_id() in the Ruby bindings. Based on a broken patch by Dan Chokola.
-   Bug <mantis>660</mantis> - Emit the current volume in broadcast\_volume\_changed.
-   Bug <mantis>689</mantis> - Initialize the command argument in xmms\_object\_emit\_f().
-   Bug <mantis>690</mantis> - Remove output-&gt;object\_mutex since it's not needed.
-   Bug <mantis>688</mantis> - snd\_mixer\_handle\_events() returns the number of events that occured on success (this isn't documented), so we need to check for err &lt; 0 to determine if an error occured or not.
-   Bug <mantis>699</mantis> - Make sure xmms\_output\_open() unlocks the API mutex.
-   Bug <mantis>705</mantis> - Fixed a typemap bug in the Java bindings.
-   Bug <mantis>707</mantis> - Use g\_usleep() instead of nanosleep() in the null plugin.

**Tobias Rundström**

-   Bug <mantis>658</mantis> - Fix complation for C89 compilers.
-   Bug <mantis>652</mantis> - rename xmmsc\_main\_status() -&gt; xmmsc\_main\_stats()
-   Bug <mantis>662</mantis> - Optimization for SQLite
-   Bug <mantis>455</mantis> - Added mDNS agent.
-   Bug <mantis>631</mantis> - Fix XING headers in MP3 files with CRC headers.
-   Bug <mantis>670</mantis> - change clientlib functions taking char\* where const char\* would be sufficient
-   Bug <mantis>673</mantis> - Remove , at end of enums.
-   Bug <mantis>668</mantis> - Set error string when asking for a ID that doesn't exsist.
-   Bug <mantis>668</mantis> - Make sure that medialib id is set before sending signal.
-   Bug <mantis>643</mantis> - Make quit function in main set a timeout and return.
-   Bug <mantis>676</mantis> - Fix rubybindings for OSX
-   Bug <mantis>681</mantis> - Don't FPE in MAD's duration calculation.
-   Bug <mantis>675</mantis> - Temporary fix for JAVA\_HOME for DrDolittle release.
-   Bug <mantis>703</mantis> - Make sure that we check return value of snd\_pcm\_open() in ALSA plugin
-   Bug <mantis>710</mantis> - Make OSS format probing work in all cases.
-   Bug <mantis>702</mantis> - Fixed crashbug in Jack plugin.
-   Bug <mantis>711</mantis> - Return NULL instead of assert in volume\_get
-   Bug <mantis>712</mantis> - Don't assert on play when output plugin isn't loaded.
-   Bug <mantis>713</mantis> - Don't assert if the volume thread isn't running.
-   Bug <mantis>716</mantis> - Utilize the ANALYZE table to speed up medialib.
-   Bug <mantis>684</mantis> - Rename Log.value to Log.percent

