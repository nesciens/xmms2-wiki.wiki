Nearly every media format defines its own set of tags, which all have subtle differences. Tags from plugins are examined and plugged into our own set of media properties.

| Medialib Property    | ID3                              | Ogg Vorbis                                                  |
|----------------------|----------------------------------|-------------------------------------------------------------|
| ARTIST               | TP1, TPE1                        | Artist                                                      |
| ALBUM                | TAL                              | Album                                                       |
| TITLE                | TT2, TIT2                        | Title                                                       |
| YEAR                 | TYE, TYER                        | Date                                                        |
| TRACKNR              | TRK, TRCK                        | Tracknumber                                                 |
| GENRE                | TCON                             | Genre                                                       |
| COMMENT              | COMM                             | Comment                                                     |
| COMMENTLANG          |                                  |                                                             |
| COMPILATION          | TXXX:MusicBrainz Album Artist Id | MUSICBRAINZ\_ALBUMARTISTID is checked for "Various Artists" |
| ALBUM\_ID            | TXXX:MusicBrainz Album Id        | Musicbrainz\_AlbumId                                        |
| ARTIST\_ID           | TXXX:MusicBrainz Artist Id       | Musicbrainz\_ArtistId                                       |
| TRACK\_ID            |                                  | Musicbrainz\_ArtistId                                       |
| PARTOFSET            |                                  | DiscNumber                                                  |
| PICTURE\_FRONT       | APIC is loaded into Medialib     |                                                             |
| PICTURE\_FRONT\_MIME | N/A                              | N/A                                                         |

------------------------------------------------------------------------

Patches are available for these properties, but are not yet in HEAD.

| Medialib Property | ID3                                               | Ogg Vorbis            |
|-------------------|---------------------------------------------------|-----------------------|
| GROUPING          |                                                   |                       |
| VERSION           | TIT3                                              |                       |
| PERFORMER         | TPE2                                              |                       |
| CONDUCTOR         | TPE3                                              |                       |
| ARRANGER          | TPE4                                              |                       |
| ORIGINAL\_ARTIST  | TOPE                                              |                       |
| ALBUM\_ARTIST     | TXXX:QuodLibet::albumartist, TXXX:ALBUMARTISTSORT |                       |
| PUBLISHER         | TPUB                                              |                       |
| COMPOSER          | TCOM                                              |                       |
| ASIN              |                                                   |                       |
| OPUS              |                                                   | Opus                  |
| ENCODEDBY         |                                                   | Encodedby, Encoded-by |
| ENCODING          |                                                   | Encoding              |
| SOURCEMEDIA       |                                                   | SourceMedia           |
| LABEL             |                                                   | Label                 |
| LABELNO           |                                                   | LabelNo               |
| EANUPN            |                                                   | EAN/UPN               |
| ISRC              |                                                   | ISRC                  |
| COPYRIGHT         |                                                   | Copyright             |
||


