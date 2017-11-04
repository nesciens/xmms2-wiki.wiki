Plugins included in the main tree
---------------------------------

### Decoder Plugins

XMMS2 can play a large selection of audio codecs contained in many different media container formats:

[[demuxing|Demuxing]] support: (able to extract the raw encoded audio components from the following containers)

| Container:        | MPEG        | MP4     | AVI | OGG | FLAC | ASF     | WAV | FLV |
|-------------------|-------------|---------|-----|-----|------|---------|-----|-----|
| Audio Extensions: | mp1 mp2 mp3 | m4a m4p |     | ogg | flac | asf wma | wav |     |
| Mixed Extensions: | mpg mpeg    | m4v mp4 | avi | ogm |      | wmv     |     | flv |

[[decoding|Decoding]] support: (ability to decode, and therefore play, raw encoded audio components from the following audio codecs)

-   [ FLAC](https://en.wikipedia.org/wiki/FLAC)
    -   [[FLAC Decoder|Component:FLAC]]
-   [ MIDI](https://en.wikipedia.org/wiki/Musical_Instrument_Digital_Interface#Standard_MIDI_files)
    -   [[.mid decoder|Component:mid1]]
    -   [[FluidSynth MIDI synthesiser|Component:fluidsynth]] ([[setup guide|MIDI playback]])
-   [ MOD](https://en.wikipedia.org/wiki/MOD_(file_format))
    -   [[Modplug Decoder|Component:modplug]]
-   [ Monkey's Audio](https://en.wikipedia.org/wiki/Monkey's_Audio)
    -   [[Monkey's Audio Decoder|Component:mac]]
-   [MPEG-1 Part 3 Layer 3 (MP3)](https://en.wikipedia.org/wiki/MP3)
    -   [[MAD Decoder|Component:mad]]
-   [ MPEG-4 Part 3](https://en.wikipedia.org/wiki/MPEG-4_Part_3) ([Advanced Audio Coding](https://en.wikipedia.org/wiki/Advanced_Audio_Coding) - AAC)
    -   [[FAAD Decoder|Component:faad]]
-   [ Musepack](https://en.wikipedia.org/wiki/Musepack)
    -   [[Musepack Decoder|Component:musepack]]
-   [ Ogg](https://en.wikipedia.org/wiki/Ogg) [ Vorbis](https://en.wikipedia.org/wiki/Vorbis)
    -   [[Vorbisfile Decoder|Component:vorbis]]
-   [ SID](https://en.wikipedia.org/wiki/SID_(file_format))
    -   [[SID Decoder|Component:sid]]
-   [ WAVE](https://en.wikipedia.org/wiki/WAVE) audio files
    -   [[Wave Decoder|Component:wave]]
-   [ Windows Media Audio](https://en.wikipedia.org/wiki/Windows_Media_Audio)
    -   [[WMA Decoder|Component:wma]]
-   [ Flash Video](https://en.wikipedia.org/wiki/FLV)
    -   [[MAD Decoder|Component:mad]]
    -   [[MPEG Layer 1/2/3 Decoder|Component:mpg123]]
    -   [[avcodec Decoders|Component:avcodec]]
    -   [[FAAD Decoder|Component:faad]]

### Transport

-   [ File](https://en.wikipedia.org/wiki/Computer_file)
    -   [[File transport|Component:file]]
-   [ DAAP](https://en.wikipedia.org/wiki/Digital_Audio_Access_Protocol)
    -   [[DAAP transport|Component:daap]]
-   [ Microsoft Media Services](https://en.wikipedia.org/wiki/Microsoft_Media_Services)
    -   [[MMS transport|Component:MMS]]
-   [ HTTP](https://en.wikipedia.org/wiki/Http)
    -   [[Curl HTTP transport|Component:curl]]

Third party plugins
-------------------

Old/Deprecated/Disused plugins
------------------------------

-   [ Speex](https://en.wikipedia.org/wiki/Speex)
    -   [[Speex Decoder|Component:speex]]

