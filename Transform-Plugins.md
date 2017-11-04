Overview
========

XMMS2 uses a flexible plugin concept called transforms (main article: [[Transforms]]). Each transform does some work to help decode the input. Transform plugins are assembled into a chain at runtime to decode each song bit-by-bit.

Transform plugins (xforms) can be categorized into the following types (and possibly more): playlists, transports, demuxers, metadata, decoders, effects, outputs, special, and others.

Plugins
=======

Playlists
---------

Playlist xforms parse and load playlist files.

-   [[ASX|Component:ASX]] - Advanced Stream Redirector xform, reads ASX playlists (made popular by Windows Media Player)
-   [[cue|Component:cue]] - Cuefile xform.
-   [[HTML|Component:HTML]] - HTML xform.
-   [[m3u|Component:m3u]] - M3U xform.
-   [[pls|Component:pls]] - PLS xform.
-   [[RSS|Component:RSS]] - RSS xform, loads RSS playlists, like podcasts.
-   [[XSPF|Component:XSPF]] - XML Shareable Playlist Format xform.

Transports
----------

Transports get raw data as a stream from a source such as a hard disk or internet radio.

-   [[CDDA|Component:CDDA]] - Compact Disc Digital Audio xform, reads audio CDs.
-   [[cURL|Component:cURL]] - cURL xform, reads http, https, ftp, and other streams.
-   [[DAAP|Component:DAAP]] - Digital Audio Access Protocol xform, reads from DAAP shares (made popular by iTunes)
-   [[file|Component:file]] - File xform, reads files from the local filesystem.
-   [[gnomevfs|Component:gnomevfs]] - GnomeVFS xform, uses Gnome's virtual filesystem to access many types of media.
-   [[MMS|Component:MMS]] - Libmms xform, reads from MMS (Microsoft Media Services) streams.
-   [[samba|Component:samba]] - Samba xform, reads from SMB shares.

Demuxers
--------

Demuxers (short for "demultiplexers") strip away container formats and pass on any relevant information from the container.

-   [[avformat|Component:avformat]] - FFmpeg xform, demuxes asf and amr streams.
-   [[mp4|Component:mp4]] - MPEG-4 xform, demuxes MPEG-4 container format (made popular by iTunes).

Metadata
--------

Metadata xforms strip out metadata like ID3 tags and vorbis comments from streams.

-   [[icymetaint|Component:icymetaint]] - ICY xform, extracts info from ICY headers in ShoutCast streams.
-   [[ID3v2|Component:ID3v2]] - ID3v2 xform, extracts ID3v2 tags.
-   [[ofa|Component:ofa]] - Libofa xform, MusicDNS fingerprinting.

Decoders
--------

Decoders turn the encoded audio data into raw audio data that can be used by effects and outputs. Many of the decoders also extract metadata.

-   [[avcodec|Component:avcodec]] - FFmpeg xform.
-   [[FAAD|Component:faad]] - Advanced Audio Coding (AAC) xform.
-   [[FLAC|Component:FLAC]] - Free Lossless Audio Codec xform.
-   [[mac|Component:mac]] - Monkey's Audio Codec xform.
-   [[mad|Component:mad]] - Libmad xform, decodes MP3.
-   [[modplug|Component:modplug]] - Modplug xform, decodes mod files.
-   [[musepack|Component:musepack]] - Musepack Living Audio Compression xform, decodes mpc files.
-   [[sid|Component:sid]] - Libsidplay2 xform, decodes SID files.
-   [[speex|Component:speex]] - Speex voice compression xform.
-   [[vorbis|Component:vorbis]] - Ogg Vorbis xform.
-   [[wave|Component:wave]] - Wave xform, decodes .wav files.

Effects
-------

Effects modify the raw audio data before it is sent to the output.

-   [[equalizer|Component:equalizer]] - Equalizer xform, to tune different frequency bands to taste.
-   [[replaygain|Component:replaygain]] - ReplayGain xform, normalizes audio according to settings stored in the file.
-   [[vocoder|Component:vocoder]] - Vocoder xform, produces a cool [vocoder](https://en.wikipedia.org/wiki/Vocoder) effect.

Outputs
-------

Outputs send the raw audio data out, usually to speakers, but also as internet radio streams or to the harddrive.

-   [[ALSA|Component:ALSA]] - Advanced Linux Sound Architecture output.
-   [[ao|Component:ao]] - Libao output.
-   [[coreaudio|Component:coreaudio]] - Coreaudio output, for Darwin/OSX.
-   [[diskwrite|Component:diskwrite]] - Diskwriter output, writes wave files to a location on the harddrive.
-   [[ices|Component:ices]] - Icecast source output, use this to create an icecast stream directly from XMMS2.
-   [[JACK|Component:Jack]] - Jack Audio Connection Kit output, low-latency audio output.
-   [[nms|Component:nms]] - Neuros OSD output.
-   [[null|Component:null]] - Null output, outputs nothing.
-   [[OSS|Component:OSS]] - Open Sound System output.
-   [[sun|Component:sun]] - Sun output, for OpenBSD.
-   [[waveout|Component:waveout]] - WaveOut output, for Windows.

Special
-------

Special xforms are built into XMMS2 and required for operation. They act as glue between certain xforms.

-   [[converter|Component:converter]] - Converts between PCM formats, often needed by effects and certain outputs.
-   [[magic|Component:magic]] - Identifies mimetypes of streams based on certain "magic bytes."
-   [[ringbuf|Component:ringbuf]] - Ringbuffer xform which can be inserted where there is a mismatch in how frequently a stream is read.

Others
------

These xforms don't fit in well in the other categories. Usually these are used to help other xforms and have little use on their own.

-   [[nulstripper|Component:nulstripper]] - Removes null bytes (not audio) at the beginning of streams. This helps the magic xform.
-   [[XML|Component:XML]] - Used as a helper for XML-based playlist xforms (like RSS and XSPF).

