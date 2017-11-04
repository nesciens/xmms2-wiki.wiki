I changed the IFS for `mlib` playlist operations and `mlib` `search|searchadd` to newline to get rid of the ^J which was showing up in the bash completions. I also changed `mlib` `search|searchadd` to use quotes around the search string so that spaces wouldn't break the completions.

so you'd do this:

    $ xmms2 mlib search artist="The 
    The Doors
    The Pogues
    $ xmms2 mlib search artist="The Pogues"

[[Benj|User:Benj]] 04:41, 2 May 2006 (CEST)

------------------------------------------------------------------------

Good work :). I was wondering how to fix the file-with-spaces problem...
Do you have any idea how to get list valid IDs for <b>jump</b>, <b>move</b> and <b>remove</b> commands ? This should be easy to fix.
[[Crazy|User:Crazy]] 19:29, 10 May 2006 (CEST)
