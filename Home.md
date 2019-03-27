# Elasticsearch notes #

In these examples, replace `beta` with whichever index you're interested in.

*Get statistics about an index*

(Look at `all > indexing > index_total` for the **document count**.)

    /beta/_stats 

*Get all the docs* (A search with no criteria, at least. WARNING: Don't use on a real index. Postman will currently hang a large response.)

    /beta/_search

*Get a specific doc by ID*

    /beta/_doc/896f9132-8b1f-44cd-91f3-2423311668f2

*Search and return specific fields*

    /beta/_search

```
{
    "query": {
        "multi_match" : {
            "query" : "example",
            "fields" : ["title", "content"]
        }
    },
    "_source": {
    	"include": [ "id", "title" ]
    }
}
```

Match on a single field
```
{
    "query": {
        "match" : {
            "title" : "example"
        }
    },
    "_source": {
    	"include": [ "id", "title" ]
    }
}
```