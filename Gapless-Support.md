In xmms2-tru.git there is preliminary support for [LAME](http://gabriel.mp3-tech.org/mp3infotag.html) encoded VBR Tags.

Before this code goes into to mainline I want some feedback.

This table tries to summarise our compliance with different LAME versions. Fill in this table with your tests.

|        |          |                         |               |                              |                                                                                                                                                                       |
|--------|----------|-------------------------|---------------|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Who    | Platform | MP3 Encoder and version | Output plugin | Working (yes, no, sometimes) | Comments                                                                                                                                                              |
| Tobias | MacOSX   | LAME 3.90               | CoreAudio     | Yes                          |                                                                                                                                                                       |
| Alex   | FreeBSD  | LAME 3.90               | OSS           | Yes                          | lame -&gt; lame, lame -&gt; non-lame, non-lame -&gt; lame, non-lame -&gt; non-lame, lame -&gt; ogg, ogg -&gt; lame, lame -&gt; lame (various seekings back and forth) |


