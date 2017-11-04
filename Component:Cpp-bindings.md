**This article or section needs to be updated.** Parts of this article or section have been identified as no longer being up to date. Please update the article to reflect recent events, and remove this text when finished.

<div style="border: dotted 3px black; text-align: center; padding:0.5em; background-color:#fbb">
**This page describes a component of XMMS2.**

The *Summary* section will be used as a basis for package descriptions, so please make sure that the text is [suited](http://people.debian.org/~walters/descriptions.html) for that. The contents of this page will be gathered automatically by a script. It is important that the *Summary* section is kept.

</div>
Summary
=======

C++ bindings for the client library.

Prerequisites
-------------

-   DrEvil or later.
-   Various [boost](http://www.boost.org) libraries/headers
    -   [boost.bind](http://www.boost.org/libs/bind/bind.html) headers
    -   [boost.function](http://www.boost.org/libs/function/index.html) headers
    -   [boost.variant](http://www.boost.org/libs/variant/index.html) headers
    -   [boost.type\_traits](http://www.boost.org/libs/type_traits/index.html) headers
    -   [boost.signals](http://www.boost.org/libs/signals/index.html) library
-   Standard conformant C++ compiler such as G++ 3.3 or later.

We use the preferred syntax of boost.function and boost.signal so any compiler that doesn't handle that won't work, they're listed [here](http://www.boost.org/doc/html/signals/tutorial.html#id2731333)

Building
--------

Just make sure the prerequisites are met and scons will build the bindings with the rest of the stuff.

Usage
-----

There are tutorials for the C++ bindings in [xmms2-tutorial.git](http://git.xmms2.org/xmms2/xmms2-tutorial/) tree.

Notes
-----

Bug <mantis>845</mantis>
