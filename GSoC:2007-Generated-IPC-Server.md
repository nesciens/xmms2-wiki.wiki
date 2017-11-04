XML Format
----------

Should use all the same conventions as [[the Client-side prototype|Generated IPC/Format]].

Things to Add/Change
--------------------

### Object/Signal/Broadcast Registration

Object initialization methods will call xmms\_ipc\_object\_register(TYPE,OBJ) on the object structure, which contains function pointers to the various methods that the object wants to register. For example, xmms\_playlist\_t might be defined like:

`typedef struct _xmms_playlist_t {`
`        void (*clear)(_xmms_playlist_t *);`
`        char **(*list)(_xmms_playlist_t *);`
`        void (*playlist_updated)(_xmms_playlist_t *);`
`} xmms_playlist_t;`

Then, xmms\_ipc\_object\_register(XMMS\_IPC\_OBJECT\_PLAYLIST,playlist) is called after the playlist\_init function fills in the function pointers. xmms\_ipc\_object\_register then knows what functions are used for different IPC signals like XMMS\_IPC\_CMD\_CLEAR and XMMS\_IPC\_SIGNAL\_PLAYLIST\_CHANGED. Instead of the playlist init code having to manually register the functions individually, it becomes one call to xmms\_ipc\_object\_register() See [1](http://people.xmms2.org/~andersg/genipc/generated.c.txt) for a more complete struct example.

Examples
--------
