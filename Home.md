# Elasticsearch notes #

In these examples, replace `beta` with whichever index you're interested in.

*Get statistics about an index*

(Look at `all > indexing > index_total` for the **document count**.)

    /beta/_stats 

*Get all the docs* (A search with no criteria, at least. WARNING: Don't use on a real index. Postman will currently hang a large response.)

    /beta/_search

*Get a specific doc by ID*

    /beta/_doc/896f9132-8b1f-44cd-91f3-2423311668f2

*Get a specific doc by ID*

    /beta/_doc/896f9132-8b1f-44cd-91f3-2423311668f2

