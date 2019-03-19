# Elasticsearch notes #

In these examples, replace `beta` with whichever index you're interested in.

_Get statistics about an index_

(Look at `all > indexing > index_total` for the **document count**.)

    /beta/_stats 

*Get a specific doc by ID*

    beta/_doc/896f9132-8b1f-44cd-91f3-2423311668f2

