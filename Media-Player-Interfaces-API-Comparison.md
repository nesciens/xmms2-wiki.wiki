### Playback control

<table>
<caption>Playback control</caption>
<thead>
<tr class="header">
<th><p>Action</p></th>
<th><p>XMMS2</p></th>
<th><p>MPD</p></th>
<th><p>BMPx</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Playback Start</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_start">playback_start</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#play">play</a></p></td>
<td><p>PlayCurrent</p></td>
</tr>
<tr class="even">
<td><p>Playback Stop</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_stop">playback_stop</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#stop">stop</a></p></td>
<td><p>PlayStop</p></td>
</tr>
<tr class="odd">
<td><p>Playback Pause</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_pause">playback_pause</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#pause">pause</a></p></td>
<td><p>PlayPause</p></td>
</tr>
<tr class="even">
<td><p>Playback Seek Milliseconds</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_seek_ms">playback_seek_ms</a></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playback Seek Seconds</p></td>
<td></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#seek">seek</a>/<a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#seekid">seekid</a></p></td>
<td><p>Seek</p></td>
</tr>
<tr class="even">
<td><p>Playback Seek Samples</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_seek_samples">playback_seek_samples</a></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Start playback of playlist item #</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_set_next">playlist_set_next</a> &amp;&amp;<br />
<a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_tickle">playback_tickle</a> &amp;&amp;<br />
<a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_start">playback_start</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#play">play</a></p></td>
<td><p>PlayTrack</p></td>
</tr>
</tbody>
</table>

### Playlist control

<table>
<caption>Playlist control</caption>
<thead>
<tr class="header">
<th><p>Action</p></th>
<th><p>XMMS2</p></th>
<th><p>MPD</p></th>
<th><p>BMPx</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Playlist Add URL</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_add">playlist_add</a></p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Add From Library</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_add_id">playlist_add_id</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#add">add</a>/<a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#addid">addid</a></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Add Multiple</p></td>
<td></td>
<td></td>
<td><p>AddUriList</p></td>
</tr>
<tr class="even">
<td><p>Playlist Add Recursive</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_radd">playlist_radd</a></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Remove</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_remove">playlist_remove</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#delete">delete</a></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Remove Multiple</p></td>
<td></td>
<td></td>
<td><p>TracklistRemoveItems</p></td>
</tr>
<tr class="odd">
<td><p>Playlist Remove all with ID</p></td>
<td></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#deleteid">deleteid</a></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Save (to URL)</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_save_current">medialib_playlist_save_current</a> &amp;&amp;<br />
<a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_export">medialib_playlist_export</a></p></td>
<td></td>
<td><p>ExportTracklist?</p></td>
</tr>
<tr class="odd">
<td><p>Playlist Load (from URL)</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_import">medialib_playlist_import</a> &amp;&amp;<br />
<a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_load">medialib_playlist_load</a></p></td>
<td></td>
<td><p>(AddUriList)</p></td>
</tr>
<tr class="even">
<td><p>Playlist Next</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_set_next_rel">playlist_set_next_rel</a> &amp;&amp; <a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_tickle">playback_tickle</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#next">next</a></p></td>
<td><p>PlayNext</p></td>
</tr>
<tr class="odd">
<td><p>Playlist Previous</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_set_next_rel">playlist_set_next_rel</a> &amp;&amp; <a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_tickle">playback_tickle</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#previous">previous</a></p></td>
<td><p>PlayPrev</p></td>
</tr>
<tr class="even">
<td><p>Playlist Set Next</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_set_next">playlist_set_next</a></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Set Next Relative</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_set_next_rel">playlist_set_next_rel</a></p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist go to Next</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_tickle">playback_tickle</a></p></td>
<td><p>(implicit in next)</p></td>
<td><p>(implicit in PlayNext)</p></td>
</tr>
<tr class="odd">
<td><p>Playlist Clear</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_clear">playlist_clear</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#clear">clear</a></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Insert URL</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_insert">playlist_insert</a></p></td>
<td></td>
<td><p>(AddUriList)</p></td>
</tr>
<tr class="odd">
<td><p>Playlist Insert From Library</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_insert_id">playlist_insert_id</a></p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist List</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_list">playlist_list</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#playlistinfo">playlistinfo</a>/<a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#playlistid">playlistid</a></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Move</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_move">playlist_move</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#move">move</a>/<a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#moveid">moveid</a></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Shuffle (modifies playlist)</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_shuffle">playlist_shuffle</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#shuffle">shuffle</a></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Shuffle (play in shuffle order)</p></td>
<td></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#random">random</a></p></td>
<td><p>ShuffleSet/ShuffleGet</p></td>
</tr>
<tr class="even">
<td><p>Playlist Sort</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_sort">playlist_sort</a></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Diff</p></td>
<td></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#plchanges">plchanges</a></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Swap</p></td>
<td></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#swap">swap</a>/<a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#swapid">swapid</a></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Repeat All</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#configval_set">configval_set</a></p></td>
<td><p><a href="http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#repeat">repeat</a></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Repeat One</p></td>
<td><p><a href="https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#configval_set">configval_set</a></p></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Current information

| Action                 | XMMS2                                                                                                                                                                                                        | MPD                                                                            | BMPx        |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|-------------|
| Info Playtime          | [playback\_playtime](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_playtime)                                                                                                           | [status](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#status)           |             |
| Info Playback Status   | [playback\_status](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_status)                                                                                                               | [status](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#status)           | SendStatus? |
| Info Current ID        | [playback\_current\_id](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_current_id)                                                                                                      | [currentsong](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#currentsong) |             |
| Info Playlist Position | [playlist\_current\_pos](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playlist_current_pos)                                                                                                    | [status](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#status)           |             |
| Info Current Song      | [medialib\_get\_info](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_get_info)([playback\_current\_id](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_current_id)) | [currentsong](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#currentsong) |             |

### Configuration control

| Action                   | XMMS2                                                                                                | MPD | BMPx |
|--------------------------|------------------------------------------------------------------------------------------------------|-----|------|
| Config Property Get      | [configval\_get](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#configval_get)           |     |      |
| Config Property Set      | [configval\_set](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#configval_set)           |     |      |
| Config Property List     | [configval\_list](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#configval_list)         |     |      |
| Config Property Register | [configval\_register](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#configval_register) |     |      |

### Library control

| Action                           | XMMS2                                                                                                                          | MPD                                                                                                                                   | BMPx |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|------|
| Library Add Entry (URL)          | [medialib\_add\_entry](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_add_entry)                          |                                                                                                                                       |      |
| Library Add To Playlist (query)  | [medialib\_add\_to\_playlist](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_add_to_playlist)             |                                                                                                                                       |      |
| Library Get ID (of URL)          | [medialib\_get\_id](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_get_id)                                |                                                                                                                                       |      |
| Library Get Info (of ID)         | [medialib\_get\_info](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_get_info)                            |                                                                                                                                       |      |
| Library Import Metadata          | [medialib\_path\_import](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_path_import)                      | (implicit in starting MPD)                                                                                                            |      |
| Library Export Playlist          | [medialib\_playlist\_export](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_export)              | [save](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#save)                                                                      |      |
| Library Import Playlist          | [medialib\_playlist\_import](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_import)              |                                                                                                                                       |      |
| Library Load Playlist            | [medialib\_playlist\_load](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_load)                  | [load](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#load)                                                                      |      |
| Library Save Current Playlist    | [medialib\_playlist\_save\_current](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_save_current) | [save](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#save)                                                                      |      |
| Library Remove Playlist          | [medialib\_playlist\_remove](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlist_remove)              | [rm](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#rm)                                                                          |      |
| Library List Playlists           | [medialib\_playlists\_list](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_playlists_list)                | [lsinfo](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#lsinfo) (returns info about dirs as well)                                |      |
| Library Rehash                   | [medialib\_rehash](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_rehash)                                 | [update](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#update)                                                                  |      |
| Library Query                    | [medialib\_select](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_select)                                 |                                                                                                                                       |      |
| Library Find                     | [medialib\_select](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_select)                                 | [find](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#find)/[search](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#search) |      |
| Library List Key Values of Type  | [medialib\_select](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#medialib_select) (depends on query)              | [list](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#list)                                                                      |      |
| Library List All Files           |                                                                                                                                | [listall](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#listall) (recursive)                                                    |      |
| Library List All Files with Info |                                                                                                                                | [listallinfo](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#listallinfo) (recursive)                                            |      |

### Session control

| Action                | XMMS2                                                                         | MPD                                                                      | BMPx |
|-----------------------|-------------------------------------------------------------------------------|--------------------------------------------------------------------------|------|
| Connect               | [connect](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#connect) | (socket connection sufficient)                                           |      |
| Connect with Password | [connect](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#connect) | [password](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#password) |      |
| Ping                  |                                                                               | [ping](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#ping)         |      |
| Daemon quit           | [quit](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#quit)       | [kill](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#kill)         |      |
| End Session           |                                                                               | [close](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#close)       |      |

### Signals

| Action                              | XMMS2                                                                                                                                  | MPD | BMPx |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|-----|------|
| Signal Config Property Change       | [broadcast\_configval\_changed](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#broadcast_configval_changed)                |     |      |
| Signal Library Entry Change         | [broadcast\_medialib\_entry\_changed](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#broadcast_medialib_entry_changed)     |     |      |
| Signal Playlist Loaded from Library | [broadcast\_medialib\_playlist\_loaded](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#broadcast_medialib_playlist_loaded) |     |      |
| Signal Current Stream ID            | [broadcast\_playback\_current\_id](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#broadcast_playback_current_id)           |     |      |
| Signal Playback Status Change       | [broadcast\_playback\_status](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#broadcast_playback_status)                    |     |      |
| Signal Playlist Change              | [broadcast\_playlist\_changed](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#broadcast_playlist_changed)                  |     |      |
| Signal Playlist Position Change     | [broadcast\_playlist\_current\_pos](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#broadcast_playlist_current_pos)         |     |      |
| Signal Playtime                     | [signal\_playback\_playtime](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#signal_playback_playtime)                      |     |      |
| Signal Visualisation                | [signal\_visualisation\_data](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#signal_visualisation_data)                    |     |      |

### I/O control

| Action       | XMMS2                                                                              | MPD | BMPx |
|--------------|------------------------------------------------------------------------------------|-----|------|
| IO Loop      | [loop](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#loop)            |     |      |
| IO Exit Loop | [exit\_loop](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#exit_loop) |     |      |
| IO In        | [ioin](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#ioin)            |     |      |
| IO Out       | [ioout](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#ioout)          |     |      |
| IO Get FD    | [get\_fd](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#get_fd)       |     |      |

### Output control

| Action                              | XMMS2                                                                                                   | MPD                                                                                | BMPx |
|-------------------------------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|------|
| Output Disable                      |                                                                                                         | [disableoutput](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#disableoutput) |      |
| Output Enable                       |                                                                                                         | [enableoutput](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#enableoutput)   |      |
| Mute (Output enable/disable toggle) |                                                                                                         |                                                                                    |      |
| Output Info                         |                                                                                                         | [outputs](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#outputs)             |      |
| Output Crossfade                    |                                                                                                         | [crossfade](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#crossfade)         |      |
| Output Set Volume                   | [playback\_volume\_set](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_volume_set) | [setvol](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#setvol)               |      |
| Output Get Volume                   | [playback\_volume\_get](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#playback_volume_get) | [status](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#status)               |      |

### Binary data storage

| Action      | XMMS2                                                                                            | MPD | BMPx |
|-------------|--------------------------------------------------------------------------------------------------|-----|------|
| Data Store  | [bindata\_store](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#bindata_store)       |     |      |
| Data Remove | [bindata\_remove](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#bindata_remove)     |     |      |
| Data Get    | [bindata\_retrieve](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#bindata_retrieve) |     |      |

### Other

| Action             | XMMS2                                                                                  | MPD                                                                            | BMPx |
|--------------------|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|------|
| Plugin List        | [plugin\_list](https://xmms2.org/epydoc/public/xmmsclient.XMMS-class.html#plugin_list) |                                                                                |      |
| Clear Error        |                                                                                        | [clearerror](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#clearerror)   |      |
| Commandlist        |                                                                                        | [commands](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#commands)       |      |
| Denied Commandlist |                                                                                        | [notcommands](http://mpd.wikia.com/wiki/MusicPlayerDaemonCommands#notcommands) |      |


