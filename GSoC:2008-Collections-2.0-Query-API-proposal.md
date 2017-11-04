Proposed Query API
------------------

In the new API ordering is done using the order collections operator. Limiting is done using the limit collections operator.

xmmsc\_coll\_query\_mediaset\_{id,info}s are provided only for convenience. They could also be achieved using xmmsc\_coll\_query\_medialist\_{id,info}s having applied order\[type=id,order=ASC\](mediaset(coll)) to the original collection.

### Getting ids

-   xmmsc\_coll\_query\_medialist\_ids (conn, coll) - one id per entry
-   xmmsc\_coll\_query\_mediaset\_ids (conn, coll) - every id once, ordered ascending by id

### Getting metadata

-   xmmsc\_coll\_query\_medialist\_infos (conn, coll, fetch) - one row per entry
-   xmmsc\_coll\_query\_mediaset\_infos (conn, coll, fetch) - every id once, ordered ascending by id
-   xmmsc\_coll\_query\_clustered\_infos (conn, coll, fetch, clusterby) - one row in recursive dicts

### Conditional fetching

These fetch one row per entry of coll1, if coll1 is a medialist, otherwise of coll2. This is useful for inserting/appending collections to playlists and for using the same window for showing mediaset (which need additional order-operators) and medialists.

-   xmmsc\_coll\_query\_ids\_if\_medialist (conn, coll1, coll2)
-   xmmsc\_coll\_query\_infos\_if\_medialist (conn, coll1, coll2, fetch)

### For compatibility

-   xmmsc\_coll\_query\_ids (conn, coll, order, limit\_start, limit\_len) - legacy-style query\_ids
-   xmmsc\_coll\_query\_infos (conn, coll, order, limit\_start, limit\_len, fetch, group) - legacy style query\_infos

