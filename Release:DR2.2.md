This is a maintenance release, fixing bugs found in [[DR2.1|Release:DR2.1]].

Release notes
=============

More good news everyone! The XMMS2 Team is releasing another bugfix release of the current Developer Release ([[DR2|Release:DR2]]) called DR2.2.

Some outstanding issues have forced us to release another maintenance release in the DR2 series instead of making a DR3 release, including the fixing of a couple of huge memory leaks. Another annoying bug is that XMMS2 doesn't work at all with newer SQLite (3.2.5 and higher) releases because of a policy change; we were misusing the API and they made such usage fail with a hard error. This has **not** been fixed in this maintenance release since it is a major change to our internal API. It will be fixed in the upcoming [[DR3|Release:DrAlban]] release.

Source is available at [[sourceforge|Download XMMS2#source]] as usual.

Now have a nice day!

ChangeLog
=========

Bugs fixed
----------

-   G. Gallino:
    -   Added checking for negative gain value. Bug <mantis>297</mantis>
-   Sebastien Cevey:
    -   Fixed buggy xmmsc\_result\_list\_first Bug <mantis>342</mantis>
-   Tilman Sauerbeck:
    -   Fix refcounting for ruby clientbindings Bug <mantis>187</mantis>
    -   Fix refcounting problems in Python clientbindings. Bug <mantis>349</mantis>
    -   Fixed a memory leak in results that store lists. Bug <mantis>353</mantis>
-   Tobias Rundstrom:
    -   Fix bad documentation in xmmsclient python bindings. Bug <mantis>328</mantis>
    -   Plug memory leak in xmms\_object\_emit\_f Bug <mantis>341</mantis>

Other Changes
-------------

-   Tilman Sauerbeck:
    -   complain about result refcount missuage in clientlib.
    -   Small fix in ruby testscript.
    -   Cleanup of ruby error handling.
-   Tobias Rundstrom:
    -   Added check so that we don't try to compile with a new version of

