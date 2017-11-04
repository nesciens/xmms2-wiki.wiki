Release Notes
-------------

Good news everyone. New release from the XMMS2 Team. DrCox is a bugfix / regression release which focuses on stability and some smaller feature enhancements. All users are recommended to upgrade to DrCox. The XMMS2 community is still growing with new users and contributors, just like any opensource project your involvement is necessary to bring the project forward. Please join us on IRC or our mailing list to participate.

A heartwarm thanks goes out to all contributors, hang-arounds and fans.

Next release is [[DrDoolittle|Release:DrDolittle]] which (despite the name) is probably going to include some big changes.

### Upgrading

The medialib will dissapear due to changes in the tables. Please make a backup of it (xmms2d makes one for you also) if you want to keep your data.

### Noteworthy changes

-   Bug <mantis>29</mantis> and Bug <mantis>484</mantis> - New mixer API.

The biggest feature introduced in DrCox is the new Mixer API. The new API supports multiple channels and doesn't suck so much for the clients to implement. All outputs (except JACK) has been ported to the new API. So enjoy.

-   Bug <mantis>121</mantis> - Fix race when writing message to clients.

A bug that has been with us for a long time that got fixed just days after the last release. Should rid us of problems with the IPC layer.

-   Bug <mantis>613</mantis> - Make it work on SQLite 3.3.3

An important fix to be compatible with newer SQLite. Please upgrade to sqlite 3.3.4 since 3.3.3 holds a stupid multithread bug.

-   Bug <mantis>624</mantis> - Set create correctly in xmms\_sqlite\_open
-   Bug <mantis>622</mantis> - Add transaction support to medialib.

During the testing period a lot of problems were found and corrected within the medialib, it should now work even better and be more stable.

### New platforms

-   Bug <mantis>607</mantis> - Add support for DragonFlyBSD
-   Bug <mantis>619</mantis> - HP-UX portability.

### Notes to client authors

No big changes for the API in this release. Some additions were made.

-   Bug <mantis>29</mantis> - The Mixer API has client functions.
-   Bug <mantis>600</mantis> - Gives you the ability to display the progress of the mediainfo reader in your client.
-   Bug <mantis>606</mantis> - Relative seeking also available.

### Full ChangeLog

**Alexander Botero-Lowry**

-   Bug <mantis>598</mantis> - Remove old code blocks.
-   Bug <mantis>437</mantis> - Update documentation for xmms2d.

**Anders Gustafsson**

-   Bug <mantis>121</mantis> - Fix race when writing message to clients.
-   Bug <mantis>587</mantis> - Fix rounding error in resampler.
-   Bug <mantis>595</mantis> - Make xmms\_medialib\_entry\_new\* propagate errors.
-   Bug <mantis>613</mantis> - Make it work on SQLite 3.3.3
-   Bug <mantis>607</mantis> - Add support for DragonFlyBSD (from Robert Sebastian Gerus)
-   Bug <mantis>620</mantis> - Set default output with scons magic instead.
-   Bug <mantis>619</mantis> - Allow platforms with "-" in name.
-   Bug <mantis>623</mantis> - Don't start medialib sessions recursivly in xmms\_medialib\_select\_and\_add
-   Bug <mantis>624</mantis> - Set create correctly in xmms\_sqlite\_open
-   Bug <mantis>625</mantis> - Use ifnull(max(id),0) in prepare\_playlist to avoid error with no playlists
-   Bug <mantis>626</mantis> - Make xmms\_sqlite\_query\_table report errors via xmms\_error\_t
-   Bug <mantis>627</mantis> - Only report errors with xmms\_log\_error, use xmms\_log\_info for info
-   Bug <mantis>633</mantis> - Add medialib\_begin debugging.
-   Bug <mantis>629</mantis> - Store url in transport to make life easier for playlistplugins.
-   Bug <mantis>634</mantis> - Make et report number of playlist loads and medialib resolves.

**Bernhard Leiner**

-   Bug <mantis>136</mantis> - Update sun output plugin.

**Chris Morgan**

-   Bug <mantis>576</mantis> - Fixes so that xmms2d doesn't abort when jackserver isn't reachable

**Daniel Chokola**

-   Bug <mantis>323</mantis> - Report FLAC bitrate from header.

**Daniel Svensson**

-   Bug <mantis>611</mantis> - XMMS2 cli client split to many files
-   Bug <mantis>610</mantis> - make query param to xmmsc\_medialib\_add\_to\_playlist const
-   Bug <mantis>577</mantis> - Teach APEv2 tag parser to parse more tags.
-   Bug <mantis>612</mantis> - Extract year from APEv2 tags.
-   Bug <mantis>618</mantis> - in xmms2 list only increase total\_playtime with valid values.
-   Bug <mantis>382</mantis> - Don't mix async/sync in xmms2 cli status

**Juho Vähä-Herttua**

-   Bug <mantis>608</mantis> - Fix faad plugin to handle MusicBrainz tags.

**Sebastien Cevey**

-   Bug <mantis>615</mantis> - xmmsc\_init now takes a const char\* instead of a char\*.
-   Bug <mantis>606</mantis> - Add relative seeking to clientlib.

**Tilman Sauerbeck**

-   Bug <mantis>29</mantis> and Bug <mantis>484</mantis> - New mixer API.
-   Bug <mantis>601</mantis> - Rename the "configlist" command to "config\_list" for consistency.
-   Bug <mantis>602</mantis> - Mark the 'autosaved' playlist as an internal one.
-   Bug <mantis>603</mantis> - Make xmms\_medialib\_entry\_to\_list() fail if 'entry' is zero.
-   Bug <mantis>549</mantis> - Ruby documentation update from Dan Chokola with some tweaks and additions by myself.
-   Bug <mantis>599</mantis> - C89 cleanup patch from Alexander Botero-Lowry.
-   Bug <mantis>604</mantis> - Add volume control to the CLI. Patch by Dan Chokola.
-   Bug <mantis>600</mantis> - Ruby bindings for the new mediainfo reader calls.

**Tobias Nygren**

-   Bug <mantis>619</mantis> - HP-UX portability.

**Tobias Rundström**

-   Bug <mantis>579</mantis> - Add topsongs command to CLI client.
-   Bug <mantis>580</mantis> - Let callback based plugins propagate error from the status\_method.
-   Bug <mantis>590</mantis> - Check medialib id before adding it to playlist.
-   Bug <mantis>600</mantis> - Added a status broadcast and a counter for the mediainfo reader.
-   Bug <mantis>600</mantis> - Add pythonbindings for the mediainfo reader status.
-   Bug <mantis>29</mantis> - Wrap the new volume API for Python.
-   Bug <mantis>605</mantis> - Let callback based plugins propagate errors.
-   Bug <mantis>29</mantis> - Fixed volume api in coreaudio plugin.
-   Bug <mantis>622</mantis> - Add transaction support to medialib.
-   Bug <mantis>627</mantis> - Report errors with xmms\_log\_error in wave plugin.

