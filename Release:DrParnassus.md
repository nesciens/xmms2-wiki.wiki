Release Notes
-------------

Awesomeness as usual..

The following contributers...

Adam Nielsen, Andres Cabrera, Andrew Potter, Benjamin Drung, Benjamin Schmitz, Christopher Rosell, Daniel Sheeler, Daniel Svensson, David Richards, Diego Biurrun, Erik Massop, Guilherme Gonçalves, Hendrik Jaeger, Jean-Charles Papin, Jonne Lehtinen, Joonas Kuorilehto, Juho Vähä-Herttua, Kyle Brantley, Rainer Wittmaack, Raphaël Bois, Sergei Trofimovich, Simonas Kazlauskas, Sivert Berg, Sébastien Cevey, Uli Franke, William Light, Yang Zhe

...were involved in in getting this release out, they have our gratitude!

### Upgrading

Notes about medialib conversion...

### Noteworthy changes

-   New query api
-   New storage backend
-   Better metadata scraping

#### For users

...

#### Bug fixes

...

### New platforms

-   Android...

### Notes to client library authors

-   XMMSV\_TYPE\_INT32 is now XMMSV\_TYPE\_INT64, other ints in the header and so on are still 32bit. The decision to replace it is in tradition of only having one number type, and we needed the larger range for seeking, playtime, and the new xmmsc\_coll\_query aggregate=sum.
-   XMMSV\_TYPE\_FLOAT has been added, which for now is only seen when using aggregate=avg in xmmsc\_coll\_query.
-   XMMSV\_TYPE\_LIST now has its restricted type before the size field. If the restricted type is set to something other than XMMSV\_TYPE\_NONE, the following entries will implicitly be of that type and not have their own type field.
-   XMMSV\_TYPE\_COLL now has its attributes written as a regular XMMSV\_TYPE\_DICT, its idlist written as a XMMSV\_TYPE\_INT64 restricted list, and operands written as an XMMSV\_TYPE\_COLL restricted list.

For changes in the available commands, see src/ipc.xml.

### Notes to client authors

-   API changes..
-   Public headers no longer pull in stdio.h and stdlib.h, so make sure to include those yourself as required.

### Notes to xform authors

-   Metadata scraper stuff
-   Public headers no longer pull in stdio.h and stdlib.h, so make sure to include those yourself as required.

### Notes to packagers

-   GLib dependency bumped to 2.32.
-   SQLite3 dependency for xmms2d dropped due to the new database backend.
-   sqlite2s4 tool converts Dr0.8 and older databases to S4. It should probably be marked as RECOMMENDED
-   There is a collection-migration tool as well, but for now that's only responsible of migrating in-development versions between eachother and not needed for upgrading stable versions for now.

### Bug fixes
