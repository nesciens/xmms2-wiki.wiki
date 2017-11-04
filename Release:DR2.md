**Developer Release 2** is the second release of XMMS 2 code. What it means:

-   Make adjustments in the API according to needs of new plugins/clients. Hopefully these are very minor (or totally non-existent if we are lucky)
-   Fix bugs
-   Add tons with new bugs and new features that will make xmms2 crash in exciting new ways.

Release notes
-------------

Hello intrawebb. The XMMS2 Team is happy to announce the release of XMMS2 [[Developer Release 2|Release:DR2]]. Delayed for a couple of weeks due to summer, beer, (plastic) women and other real life nonsense, we release a feature-packed second version of XMMS2. This release is the direct result of feedback from DR1 on both APIs, functionality and behaviour. We would like to thank everyone who provided us with feedback, patches and encouragement.

We've come quite a long way since DR1 and DR1.1, and not just code-wise.. Our *\#xmms2* channel on Freenode has grown considerably, with users and client developers frequently coming and going, or simply lurking around. Project-wise, there have been a number of small improvements here and there:

-   A new mini-homepage at xmms2.xmms.org (featuring a cool map, of all things!)
-   A new 'contribs' page at xmms2.xmms.org/contrib/
-   The [Bug tracker](http://bugs.xmms2.org) becoming more and more integral to the process of working on XMMS2 code, especially with:
-   The use of specific [[commit tags|ChangeLog Format]] to categorise changes to the code tree.
-   Not related specifically to the XMMS2 team, but new [[XMMS2 Clients|Clients]] have been popping up like mushrooms, as developers have dared to install XMMS2 and been inspired to create some funky clients.
-   An increased rate of contributions and bug fixes from other users and developers than just the XMMS2 team. (keep them coming!)
-   Also thanks to the freenode channel, we've been receiving feature requests from certain specialised users (read: DJs) about things they'd like to see in XMMS2. Stay tuned while we work on these..

This release breaks the client API, the plugin API, as well as your current medialib. Please understand that this is pre-release software and should only be downloaded and used by developers not end-users.

To review the ChangeLog please check the wiki <http://xmms2.org/> To download source code please surf to the [[Download|Download XMMS2]] page.

Oh, and happy birthday to Sham!

ChangeLog
---------

### New Features

-   Alexander Botero-Lowry:
    -   Added man pages. Bug <mantis>272</mantis>
    -   NetBSD support Bug <mantis>225</mantis>
-   Alexander Rigbo:
    -   Add xmmsc\_medialib\_playlists\_list command. Bug <mantis>229</mantis>
    -   Added clientlib function to delete a playlist. Bug <mantis>221</mantis>
-   Magnus Bjernstad:
    -   translate numeric genres to names. Bug <mantis>237</mantis>
    -   Added medialib\_path\_import to PythonAPI Bug <mantis>240</mantis>
    -   Added medialib\_get\_id to PythonAPI Bug <mantis>240</mantis>
    -   added playlist\_remove to PythonAPI Bug <mantis>240</mantis>
    -   Added playlists\_list command. Bug <mantis>240</mantis>
    -   Add configval\_register to python bindings Bug <mantis>232</mantis>
-   Tilman Sauerbeck:
    -   Updated to new xmmsclient API. Removed typed methods to retrieve result value, use Result\#value instead. Bug <mantis>235</mantis>
-   Tobias Rundstrom:
    -   Added medialib\_playlist\_loaded method to Python. Bug <mantis>280</mantis>
    -   Added medialib\_playlist\_loaded signal. Bug <mantis>280</mantis>
    -   Added a command in the cli for instant loading of playlists. Bug <mantis>220</mantis>
    -   Added support for integers in medialib. Bug <mantis>254</mantis>
    -   Report bitrate in bps instead of kbps. Bug <mantis>246</mantis>
    -   Updated Python bindings to new list / dict API. Bug <mantis>235</mantis>
    -   Make lists and dicts able to carry ints as well as strings in the same resultset. Bug <mantis>235</mantis>
-   Tuure Laurinolli:
    -   Partial windows support for clientlib Bug <mantis>116</mantis>
-   Vegard Nossum:
    -   Added new URL parser that also supports IPv6 Bug <mantis>245</mantis>

### Bugs fixed

-   Alexander Botero-Lowry:
    -   Use the correct symbol in ossaudio-test. Bug <mantis>288</mantis>
    -   Added a flush command in the OSS driver to fix sampleformat changes. Bug <mantis>248</mantis>
    -   Make it build on OpenBSD. Bug <mantis>214</mantis>
-   Anders Gustafsson:
    -   Fix to UCS2 encoded text frames in id3v2.2/2.3 Bug <mantis>290</mantis>
    -   Don't steal another xmms2d's ipc unix-socket. Bug <mantis>283</mantis>
    -   Fix get\_mediainfo in flac by actually using mode flag in init. Bug <mantis>258</mantis>
    -   Give startup/shutdown.d-scripts full environment. Bug <mantis>285</mantis>
    -   Call init in decoders before get\_mediainfo, mode arg to init. Bug <mantis>128</mantis>
-   Ma Xuan:
    -   Make sure that ringbuffer data is correct after seeking. Bug <mantis>243</mantis>
-   Michael Lindgren:
    -   Better errorhandling in html export command. Bug <mantis>222</mantis>
-   Sham Chukoury:
    -   Allow config file to be specified as command line option Bug <mantis>256</mantis>
    -   Fix output.plugin config property not registered when plugin specified on cmd line Bug <mantis>253</mantis>
    -   Fix log init sequence, remove unused log regexp Bug <mantis>234</mantis>
-   Tilman Sauerbeck:
    -   Updated Wave plugin to new decoder plugin API. Bug <mantis>128</mantis>
-   Tobias Rundstrom:
    -   Add 64bytes ints on file operations. Bug <mantis>270</mantis>
    -   Remove EXTINFO parser from m3u plugin since it often gives us bad data. Bug <mantis>262</mantis>
    -   Fixed some strange things in ipc layer that could cause busy-loops on disconnect. Bug <mantis>261</mantis>
    -   Validate all strings inserted into DB to be UTF-8 Bug <mantis>265</mantis>
    -   FIxed a bug in medialib that could return wild integers if property was not found.
    -   Fix position problems with sorting. Bug <mantis>264</mantis>
    -   Bugfix output plugin configvalue. Bug <mantis>253</mantis>
    -   Fixed a deadlock in the transport layer. Bug <mantis>233</mantis>
    -   Fixed a stupid bug with config value changed signal. Changed from list to a dict. Bug <mantis>242</mantis>
    -   g\_direct\_hash on string keys are \*not\* a good idea Bug <mantis>241</mantis>
    -   xmms2d now handle long strings. Bug <mantis>228</mantis>
    -   Fixed so that we signal before we quit if IPC failed. Bug <mantis>217</mantis>
    -   SO\_REUSEADDR was moved to a better place. Bug <mantis>226</mantis>
    -   Better error handling in log functions. Bug <mantis>216</mantis>
    -   Passing the environ to scons Bug <mantis>215</mantis>
    -   Fix bug \#189 by removing entries from the playlist that are not valid.
-   Vegard Nossum:
    -   Fixed NULL strings to msg\_put\_string Bug <mantis>211</mantis>

### Clientlib Changes

-   Tilman Sauerbeck:
    -   Properly sort the list that's returned by xmms\_config\_listvalues().
    -   Empty lists in results are now handled properly.
-   Tobias Rundstrom:
    -   changed OUTPUT\_STATUS\_ to PLAYBACK\_STATUS\_
    -   removed xmmsc\_result\_get\_playlistchange since this now is a dict
    -   added xmmsc\_configval\_register. Clients can now register configuration values.
    -   added get\_id function to medialib. Returns id number for a URL
    -   add xmmsc\_medialib\_remove\_entry that removes something from the medialib
-   Tuure Laurinolli:
    -   added xmmsc\_sqlite\_prepare\_string for correct sql escaping.
    -   Added query generators that can create select statements for multiple criterions.

### Other Changes

-   Daniel Pearson:
    -   PYTHON: Added syncronous proxy class for API
    -   PYTHON: Added output\_status enum to API
    -   PYTHON: renamed hash to dict to be conformed with the rest of the API
    -   PYTHON: Exposed get\_type() call
    -   PYTHON: Fixed problem with value() which didn't return hashtable.
-   Daniel Svensson:
    -   CLI: Added sort command
    -   PLAYLIST: Added sorting functionality
    -   CLI: xmms2 mlib addpath now handles relative paths
-   Heikki Orsila:
    -   PRIVATE: Various clientlib cleanups.
-   Michael Lindgren:
    -   CURL: Fix some issues with broken streams and headers in HTTP stream plugin.
-   Sham Chukoury:
    -   cli client: change mlib addall to mlib loadall, split cmd\_mlib into smaller functions
-   Tilman Sauerbeck:
    -   CLI:Fixed config file related memory leaks.
    -   CLI:Fixed the 'quit-msg' in 'xmms2 status'
-   Tobias Rundstrom:
    -   PLUGINMAJOR: Added versioning on plugins.
    -   changed argument to xmms functions to a callable instead of a class
    -   PYTHON: renamed python\_loop() to loop() and made xmms argument to XMMSSync optional.
    -   CURL: fixed bug \#209, set SSL\_VERIFYPEER/HOST to 0
    -   PYTHON: added playlist\_changed\_actions\_t as constants
    -   PRIVATE: changed OUTPUT\_STATUS to PLAYBACK\_STATUS
    -   RUBY: Removed playlist\_changed
    -   PYTHON: removed playlist\_changed
    -   PLAYLIST: changed playlist changed msg to a dict instead of a own type
    -   MAD: Cleaned up ID3v2 code and removed a strange bug with TXXX fields.
    -   CLI: add 'mlib queryadd' for wild querys that should be added to the playlist
    -   PYTHON: remove glib dependency. If you are using setup\_with\_gmain() in your python application you need to rework it. Example will be presented in due time.
    -   MEDIALIB: Fixed a quoting bug with xmmsc\_medialib\_add\_to\_playlist()
    -   PYTHON: clean-up and made pythonapi fully unicode aware
    -   MAD: Added support for ID3v2.4 tags.
    -   MAD: add warning if plugin not found!
-   Tuure Laurinolli:
    -   CLI: Added mulitple selections for searchadd also
    -   CLI: Added multiple selections to xmms2 mlib select, closes bug \#183
    -   PYTHON: changed HASHLIST to DICTLIST. old symbols.

