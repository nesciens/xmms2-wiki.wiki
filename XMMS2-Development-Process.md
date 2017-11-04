This is an overview of the XMMS2 development process - it covers the process to go through when modifying code that ends up in the main code tree (*xmms2-devel*), as well as outlining other trees.

Change process
--------------

-   Get an idea for a feature/plugin, or find a bug somewhere. Optionally [[discuss it|About#contact_info]] with other people in the XMMS2 community. Optionally start one or more wiki pages outlining the idea and link them to [[Developer Ideas]]

1.  [[File a bug or feature report|Reporting bugs]]. You will need to register on the Mantis bug tracker if you don't already have an account.
    -   If you've already got code to submit (e.g. a new plugin), you'll still need to file a report - it's how we track changes to the codebase. Skip step 2.

2.  If you're not lazy and you think you're up to it, work on the bug or feature or plugin and submit your file(s) via Mantis.
    -   If your code is too complex to submit via Mantis (e.g. too many files), you might want to [[contact us|About#contact_info]] via e-mail or IRC to discuss a more convenient way of submitting your code.
    -   You can seek feedback from the XMMS2 community by offering code and patches for review while working on the problem, before submission.

3.  If your submission is deemed of good enough quality (i.e. works, doesn't introduce any obvious bugs, memleaks, and so on), it will be merged into one of the code trees and eventually end up in *xmms2-devel*.
    -   When committing a change, a number of [[commit tags|ChangeLog Format]] will be used. See [ Repository-tracker integration](#repository-tracker_integration)

4.  The bug/feature report will be closed on mantis with the matching git commit ID.
5.  You'll probably end up in the *AUTHORS* file, if you're not in there already.

In summary: The Mantis issue tracker is a **vital** component of, and primary entry point to the XMMS2 development process. Use it well.

### Repository-tracker integration

The XMMS2 [Mantis issue tracker](http://bugs.xmms2.org) and [gitweb repository interface](http://git.xmms2.org) are integrated web services that refer to each other:

-   When resolving an issue, a git commit ID is required, which allows us to easily track down which commit reportedly fixed a certain issue.
-   The gitweb interface parses the various [[commit tags|ChangeLog Format]] and provides hyperlinks back to the issue tracker so that anyone can figure out exactly what bug is fixed, or what feature is implemented, by a specific commit.

The development process has largely evolved thanks to the de-facto standardised commit tags and subsequent service integration.

#### Examples of using commit tags

*Changing the mime-handling to make decoders register magic.*

-   Is a feature request in mantis, add FEATURE(123)
-   would change the decoder api and force plugins to do the registering, old plugins wont work, add PLUGINMAJOR

` FEATURE(123),PLUGINMAJOR: New shiny mimehandling`

------------------------------------------------------------------------

*Adding pcm-visdata.*

-   Feature request in mantis - FEATURE(321)
-   Adds new features to clientlib. Existing features are not affected, old clients will continue to work, but new clients using the new feature will not work with old clientlib. CLIENTMINOR

` FEATURE(321),CLIENTMINOR: Add pcm-visdata`

Releases
--------

There is no firm release calendar or roadmap for XMMS2. The release cycle is typified as follows:

1.  File a new feature request titled to the next release name as per [[Versioning]].
2.  Identify bugs to fix and features to implement as reported on the issue tracker and add them as child issues of the release issue.
3.  Once all (or most of) the children issues of the release issue have been resolved, prepare a release, as per [[Release Checklist]]
    -   Some issues may be re-categorised as low-priority issues, dropped from the current release cycle and moved forward to the next release cycle. This can happen especially if there have been a number of important updates to the codebase and no releases have been made for a fairly long time.

Code trees
----------

These are the trees found at <http://git.xmms2.org>

-   [xmms2-anders](http://git.xmms2.org/xmms2/xmms2-anders/)
    -   [[Anders|User:Anders Waldenborg]]' tree - where lots of code ninja happens.
-   [xmms2-devel](http://git.xmms2.org/xmms2/xmms2-devel/)
    -   The main development tree, where all approved changes end up.
-   [xmms2-eleusis](http://git.xmms2.org/xmms2/xmms2-eleusis/)
    -   [[Sham|User:Sham Chukoury]]'s tree - where minor bug fixes and documentation fixes are occasionally committed.
-   [xmms2-jlt](http://git.xmms2.org/xmms2/xmms2-jlt/)
    -   [[Jens|Jens Taprogge]]' tree - where changes relating to Debian packaging are made.
-   [xmms2-nano](http://git.xmms2.org/xmms2/xmms2-nano/)
    -   [[Daniel|User:Daniel Svensson]]'s tree.
-   [xmms2-stable](http://git.xmms2.org/xmms2/xmms2-stable/)
    -   The stable tree, where code from the *xmms2-devel* tree ends up prior to a release.
-   [xmms2-tilman](http://git.xmms2.org/xmms2/xmms2-tilman/)
    -   [[Tilman|User:Tilman Sauerbeck]]'s tree - where some code ninja happens.
-   [xmms2-tru](http://git.xmms2.org/xmms2/xmms2-tru/)
    -   [[Tobias|User:Tobias Rundström]]'s tree - where even more code ninja happens.

See Also
--------

-   [[Submitting code]]
-   [[Alternate XMMS2 development process|IRC Quotes/2005#2005-04-11]]
-   [[ChangeLog Format]]
-   [[Versioning]]
-   [[Release Checklist]]

