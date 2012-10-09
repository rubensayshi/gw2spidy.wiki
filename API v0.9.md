API v0.9
========

Version
-------
To be able to maintain backwards compatibility all API methods contain a {version} parameter, 
the following document describes how the API behaves when using *v0.9* as version.


Formats
-------
The API can be used to return data in the following formats:

* json
* csv

All API methods contain a {format} parameter, use either of the above, undercase!

API Methods
-----------

* [Item List](#item-list)
* [Item Listings](#item-listings)
* [Item Data](#item-data)
* [Item Price](#item-price)
* [Gem Price](#gem-price)

<a id="item-list"></a>Item List
-------------------------------
* results are cached server side for up to 24 hours

```
/api/{version}/{format}/items/{page}
```