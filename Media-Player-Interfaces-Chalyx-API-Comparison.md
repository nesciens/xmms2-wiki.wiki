<table>
<caption>Client API Comparison</caption>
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
<td><p>playback_start</p></td>
<td><p>play</p></td>
<td><p>PlayCurrent</p></td>
</tr>
<tr class="even">
<td><p>Playback Stop</p></td>
<td><p>playback_stop</p></td>
<td><p>stop</p></td>
<td><p>PlayStop</p></td>
</tr>
<tr class="odd">
<td><p>Playback Pause</p></td>
<td><p>playback_pause</p></td>
<td><p>pause</p></td>
<td><p>PlayPause</p></td>
</tr>
<tr class="even">
<td><p>Playback Seek Milliseconds</p></td>
<td><p>playback_seek_ms</p></td>
</tr>
<tr class="odd">
<td><p>Playback Seek Seconds</p></td>
<td></td>
<td><p>seek/seekid</p></td>
<td><p>Seek</p></td>
</tr>
<tr class="even">
<td><p>Playback Seek Samples</p></td>
<td><p>playback_seek_samples</p></td>
</tr>
<tr class="odd">
<td><p>Start playback of playlist item #</p></td>
<td><p>playlist_set_next &amp;&amp;<br />
playback_tickle &amp;&amp;<br />
playback_start</p></td>
<td><p>playid??</p></td>
<td><p>PlayTrack</p></td>
</tr>
<tr class="even">
<td><p>Playlist Add</p></td>
<td><p>playlist_add, playlist_add_id</p></td>
<td><p>(add)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Add Multiple</p></td>
<td></td>
<td></td>
<td><p>AddUriList</p></td>
</tr>
<tr class="even">
<td><p>Playlist Remove</p></td>
<td><p>playlist_remove</p></td>
<td><p>delete</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Remove Multiple</p></td>
<td></td>
<td></td>
<td><p>TracklistRemoveItems</p></td>
</tr>
<tr class="even">
<td><p>Playlist Remove all with ID</p></td>
<td></td>
<td><p>deleteid (playlist ID)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Save</p></td>
<td><p>(medialib_playlist_export)</p></td>
<td><p>save (to playlist dir)</p></td>
<td><p>ExportTracklist?</p></td>
</tr>
<tr class="even">
<td><p>Playlist Load</p></td>
<td><p>(medialib_playlist_import &amp;&amp; medialib_playlist_load)</p></td>
<td><p>load (from playlist dir)</p></td>
<td><p>(AddUriList)</p></td>
</tr>
<tr class="odd">
<td><p>Playlist Next</p></td>
<td><p>playlist_set_next_rel &amp;&amp; playback_tickle</p></td>
<td><p>next</p></td>
<td><p>PlayNext</p></td>
</tr>
<tr class="even">
<td><p>Playlist Previous</p></td>
<td><p>playlist_set_next_rel &amp;&amp; playback_tickle</p></td>
<td><p>previous</p></td>
<td><p>PlayPrev</p></td>
</tr>
<tr class="odd">
<td><p>Playlist Set Next</p></td>
<td><p>playlist_set_next</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Set Next Relative</p></td>
<td><p>playlist_set_next_rel</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist go to Next</p></td>
<td><p>playback_tickle</p></td>
<td><p>(implicit in next)</p></td>
<td><p>(implicit in PlayNext)</p></td>
</tr>
<tr class="even">
<td><p>Playlist Clear</p></td>
<td><p>playlist_clear</p></td>
<td><p>clear</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Insert</p></td>
<td><p>playlist_insert, playlist_insert_id</p></td>
<td></td>
<td><p>(AddUriList)</p></td>
</tr>
<tr class="even">
<td><p>Playlist List</p></td>
<td><p>playlist_list</p></td>
<td><p>playlistinfo/playlistid</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Move</p></td>
<td><p>playlist_move</p></td>
<td><p>move/moveid</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Shuffle (modifies playlist)</p></td>
<td><p>playlist_shuffle</p></td>
<td><p>shuffle</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Shuffle (play in shuffle order)</p></td>
<td></td>
<td><p>random</p></td>
<td><p>ShuffleSet/ShuffleGet</p></td>
</tr>
<tr class="even">
<td><p>Playlist Sort</p></td>
<td><p>playlist_sort</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Diff</p></td>
<td></td>
<td><p>plchanges</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Delete</p></td>
<td></td>
<td><p>rm</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Swap</p></td>
<td></td>
<td><p>swap/swapid</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Playlist Repeat All</p></td>
<td><p>configval_set</p></td>
<td><p>repeat</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Playlist Repeat One</p></td>
<td><p>configval_set</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Info Playtime</p></td>
<td><p>playback_playtime</p></td>
<td><p>status (returns additional data)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Info Playback Status</p></td>
<td><p>playback_status</p></td>
<td><p>status (returns additional data)</p></td>
<td><p>SendStatus?</p></td>
</tr>
<tr class="even">
<td><p>Info Current ID</p></td>
<td><p>playback_current_id</p></td>
<td><p>currentsong? (returns metadata)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Info Playlist Position</p></td>
<td><p>playlist_current_pos</p></td>
<td><p>status (returns additional data)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Info Current Song</p></td>
<td><p>medialib_get_info(playback_current_id)</p></td>
<td><p>currentsong</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Config Property Get</p></td>
<td><p>configval_get</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Config Property Set</p></td>
<td><p>configval_set</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Config Property List</p></td>
<td><p>configval_list</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Config Property Register</p></td>
<td><p>configval_register</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library Add Entry</p></td>
<td><p>medialib_add_entry</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library Add To Playlist</p></td>
<td><p>medialib_add_to_playlist</p></td>
<td><p>add</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library Get ID (of URL)</p></td>
<td><p>medialib_get_id</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library Get Info (of ID)</p></td>
<td><p>medialib_get_info</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library Import Metadata</p></td>
<td><p>medialib_path_import</p></td>
<td><p>(implicit in starting MPD)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library Export Playlist</p></td>
<td><p>medialib_playlist_export</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library Import Playlist</p></td>
<td><p>medialib_playlist_import</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library Load Playlist</p></td>
<td><p>medialib_playlist_load</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library Save Current Playlist</p></td>
<td><p>medialib_playlist_save_current</p></td>
<td><p>(save)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library Remove Playlist</p></td>
<td><p>medialib_playlist_remove</p></td>
<td><p>(rm?)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library List Playlists</p></td>
<td><p>medialib_playlists_list</p></td>
<td><p>lsinfo (returns info about dirs as well)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library Rehash</p></td>
<td><p>medialib_rehash</p></td>
<td><p>(update??)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library Query</p></td>
<td><p>medialib_select</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library Find</p></td>
<td><p>medialib_select (depends on query)</p></td>
<td><p>find/search</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library List Key Values of Type</p></td>
<td><p>medialib_select (depends on query)</p></td>
<td><p>list</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library List All Files</p></td>
<td></td>
<td><p>listall (is recursive)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Library List All Files with Info</p></td>
<td></td>
<td><p>listallinfo (is recursive)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Library List Dir?</p></td>
<td></td>
<td><p>lsinfo</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Connect</p></td>
<td><p>connect</p></td>
<td><p>(socket connection sufficient?)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Connect with Password</p></td>
<td><p>connect</p></td>
<td><p>password</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Ping</p></td>
<td><p>(hello???)</p></td>
<td><p>ping</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Daemon quit</p></td>
<td><p>quit</p></td>
<td><p>kill</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>End Session</p></td>
<td><p>(disconnect???)</p></td>
<td><p>close</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>(following items set signal callbacks)</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Signal Config Property Change</p></td>
<td><p>broadcast_configval_changed</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Signal Library Entry Change</p></td>
<td><p>broadcast_medialib_entry_changed</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Signal Playlist Loaded from Library</p></td>
<td><p>broadcast_medialib_playlist_loaded</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Signal Current Stream ID</p></td>
<td><p>broadcast_playback_current_id</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Signal Playback Status Change</p></td>
<td><p>broadcast_playback_status</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Signal Playlist Change</p></td>
<td><p>broadcast_playlist_changed</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Signal Playlist Position Change</p></td>
<td><p>broadcast_playlist_current_pos</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Signal Playtime</p></td>
<td><p>signal_playback_playtime</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Signal Visualisation</p></td>
<td><p>signal_visualisation_data</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>IO Loop</p></td>
<td><p>loop</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>IO Exit Loop</p></td>
<td><p>exit_loop</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>IO In</p></td>
<td><p>ioin</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>IO Out</p></td>
<td><p>ioout</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>IO Get FD</p></td>
<td><p>get_fd</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Plugin List</p></td>
<td><p>plugin_list</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Output Disable</p></td>
<td></td>
<td><p>disableoutput</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Output Enable</p></td>
<td></td>
<td><p>enableoutput</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Mute (Output enable/disable toggle)</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Output Info</p></td>
<td></td>
<td><p>outputs</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Output Crossfade</p></td>
<td></td>
<td><p>crossfade</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Output Set Volume</p></td>
<td><p>configval_set</p></td>
<td><p>setvol</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Output Get Volume</p></td>
<td><p>configval_get</p></td>
<td><p>status (returns additional data)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Clear Error</p></td>
<td></td>
<td><p>clearerror</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Commandlist</p></td>
<td></td>
<td><p>commands</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Denied Commandlist</p></td>
<td></td>
<td><p>notcommands</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>MPRIS Capabilities</p></td>
<td><p>multi-tracklist, can-seek</p></td>
<td></td>
<td><p>multi-tracklist, can-seek</p></td>
</tr>
</tbody>
</table>

See Also
--------

-   [[Media Player Interfaces]]

