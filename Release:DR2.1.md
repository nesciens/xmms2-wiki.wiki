This is a maintenance release, fixing bugs found in [[Release:DR2]].

Release notes
=============

Good news everyone! The XMMS2 Team is releasing a bugfix release of the current Developer Release ([[DR2|Release:DR2]]) called DR2.1. This corrects some annoyances found by the community, the most prominent of those being an ID3v2.3 parsing error.

This release is compatible with DR2 and will not break the plugin API, medialib or client communication (we think).

We are now focusing on the last planned DR ([[DR3|Release:DrAlban]]). Starting with the release of DR2.1, we now have two main trees - the [devel tree](http://git.xmms2.org/xmms2/xmms2-devel/), where more radical changes take place, and the [stable tree](http://git.xmms2.org/xmms2/xmms2-stable/). The planned features and changes for DR3 are tracked on our Mantis bug tracker under under Bug <mantis>317</mantis>. Your feedback is important for DR3 since we are aiming to stabilise the API after this.

Source is available at [[sourceforge|Download XMMS2#source]] as usual.

Now have a nice day!

ChangeLog
=========

New Features
------------

-   Alexander Botero-Lowry:
    -   Install the manpages with SCons Bug <mantis>300</mantis>
-   Tobias Rundstrom:
    -   SCons configuration now logs ConfigErrors to config.log. Bug <mantis>307</mantis>

Bugs fixed
----------

-   Alexander Botero-Lowry:
    -   Fixed typo in OSS plugin. Bug <mantis>326</mantis>
-   Alexander Rigbo:
    -   Initialize GError variable before using it. Bug <mantis>318</mantis>
-   Anders Gustafsson:
    -   Remove leftover debug assertion in resampler. Bug <mantis>314</mantis>
    -   Remove bogus code in id3v2-reader that made tags not read. Bug <mantis>293</mantis>
-   Daniel Svensson:
    -   cmdline -i <url> sets ipcpath Bug <mantis>316</mantis>
    -   Added srand before rand. Bug <mantis>315</mantis>
-   Jens Taprogge:
    -   Fixed ruby compilation. Bug <mantis>294</mantis>
-   Sébastien Cevey:
    -   Fixed some incorrect documentation. Bug <mantis>308</mantis>
-   Tobias Rundstrom:
    -   Handle exception on UTF-8 convertion error. Bug <mantis>325</mantis>
    -   Removed global result refholder. Bug <mantis>301</mantis>
    -   Better errorhandling when we can't initialize the outputplugin. Bug <mantis>296</mantis>

