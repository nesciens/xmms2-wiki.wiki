The playlist is simply an array of xmms\_playlist\_entry\_t (ie integers) pointing to an id in the media database. The interface from [[output|Component:Output]] is *xmms\_playlist\_current\_entry* to retrieve the song to play now and *xmms\_playlist\_advance* to go to the song supposed to be played next. The interface for clients is *set\_pos* and *set\_pos\_rel*, which sets the next entry to play (returned by *xmms\_playlist\_current\_entry*). These functions cause the playlist to jump to an absolute position, or relative to current position, respectively. Observe that they DON'T stop playing of current song, you need to give the [[output|Component:Output]] some extra love with *xmms\_output\_tickle* to make it play the song.

Design Rationale
----------------

-   [[Output|Component:Output]] redesign - In order to have a simple easy to understand playlist we should redesign the output. It needs to make use of a very easy list as the new playlist is going to be.
-   Make the playlist\_entry\_t just an mid (medialib id) - We could save all strings in the medialib and just let the entry be a uint, all operations are done directly against the medialib.
    -   Pros
        -   We could hold a HUGE playlist.
        -   No memory allocations except a uint when adding a entry.
        -   We don't need to worry about where to find the information. It's all in the db.
    -   Cons
        -   We are depending on sqlite.
-   Redo the playlist - The playlist could be just a array since the playlist\_entry is a int. Easy to index and change in, not much overhead.

Overall problems with this approach is that we need to break the client API, because we will remove the playlist id and only have mids and positions. That means that client acts on positions instead. xmms\_playlist\_remove (id) becomes xmms\_playlist\_remove (pos).

Updated API calls in client lib
-------------------------------

All playlist commands now expect a position, not a id number. The list command will give you the pos for each entry. The position counter *starts at 1* 0 means that there is no current position.

The medialib entries have an id. You can ask for mediainfo with the medialib id without having the entry in the playlist (BONUS). The medialib id will always be &gt; 0. 0 means error or no entry.

### New Methods

-   *xmmsc\_playlist\_current\_pos* - returns the current position of the playlist.

### Changed methods

-   *xmmsc\_playlist\_set\_next* - removed type field and made it absolute all the time.
-   *xmmsc\_playlist\_getmediainfo* is now named *xmmsc\_medialib\_get\_info*.
-   *xmmsc\_playlist\_medialibadd* is now named *xmmsc\_medialib\_add\_to\_playlist*
-   *xmmsc\_broadcast\_playlist\_entry\_changed* is now named *xmmsc\_broadcast\_medialib\_entry\_changed*.

See also
--------

-   [[Design of XMMS2]]

