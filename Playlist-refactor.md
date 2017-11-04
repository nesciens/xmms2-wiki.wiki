The new playlist will be able to have different backends. And all playlist is handled the same way. It should follow the current API quite closely with some modifications.

1.  All playlist calls should have a "identifier" argument ( playlist\_new (identifier), playlist\_clear (identifier), playlist\_add (identifier) )
2.  Signals should be emitted with the identifer argument
3.  a new call that switchs current playlist to identifer should be implemented (playlist\_switch (identifer))

The primary storage backend for playlists should probably be a sqlite db. (not using the current medialib.db, but playlists.db because of locking issues).

Rough todo list:

-   Make playlist module able to switch backend
-   add identifer to each call
-   make a sqlite backend
-   remove current playlists implementation in medialib.c
-   add other backends?

Backends:

backends should be able to only overrule certain calls to playlist module. like xmms\_playlist\_advance for example. possible api:

`b = xmms_playlist_backend_register ("backend name");`
`xmms_playlist_backend_add_method (XMMS_PLAYLIST_BACKEND_ADVANCE, my_advance);`

See Also
--------

-   [[Collections]]

1.  [How I Learned to Stop Worrying and Love Collections](http://people.xmms2.org/~andersg/playlists-and-stuff.txt)
2.  [Continued Thoughts on Collections](http://people.xmms2.org/~theefer/reply-anders-collections.txt)
3.  [Reply to 'Continued Thoughts on Collections'](http://people.xmms2.org/~andersg/playlists-and-stuff-reply-reply.txt)
4.  [Reply to "Reply to 'Continued Thoughts on Collections'"](http://people.xmms2.org/~theefer/second-reply-anders-collections.txt)
5.  [Reply to "Reply to 'Reply to 'Continued Thoughts on Collections''"](http://people.xmms2.org/~andersg/playlists-and-stuff-reply-reply-reply-reply.txt)
6.  [Reply to « Reply to "Reply to 'Reply to 'Continued Thoughts on Collections''" »](http://people.xmms2.org/~theefer/third-reply-anders-collections.txt)
7.  [Subsequent Reply](http://people.xmms2.org/~andersg/playlists-and-stuff-reply-reply-reply-reply-reply-reply.txt)

