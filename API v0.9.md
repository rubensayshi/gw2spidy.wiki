API v0.9
========

THIS IS A DRAFT, IT IS NOT IMPLEMENTED YET!!
============================================


<a id="errors"></a>Errors
-------------------------
Atm I'm focusing on getting out as much functionality, error reporting is done by returning a 404 error.  
Make sure you check those headers!!


<a id="version"></a>Version
---------------------------
To be able to maintain backwards compatibility all API methods contain a {version} parameter, 
the following document describes how the API behaves when using **v0.9** as version.

<a id="version"></a>Paging
--------------------------
Where there are more then x amount of results (atm for the item list and the item listings this is 100) the results are paged.  
Based on the current "page" in the reponse and the "last_page" you should be able to get all data ;-)  


<a id="formats"></a>Formats
-------
The API can be used to return data in the following formats:

- **json**
- **csv**

All API methods contain a {format} parameter, use either of the above, *undercase*!

**NOTE** I'm not a fan of CSV and I *hate* XML, 
however I realise many people will want to use CSV for spreadsheets or other market related software so it's worth including in my API, XML will never happen though, don't bother asking :P

The documentation (for now) will be focused on JSON, the CSV output will have the same data, except the first row will be the headers ofcourse!


<a id="api-methods"></a>API Methods
-----------
* [Type List](#type-list)
* [Discipline List](#discipline-list)
* [Rarity List](#rarity-list)

* [Type List](#item-list)
* [Item Listings](#item-listings)
* [Item Data](#item-data)
* [Item Price](#item-price)

* [Recipe Price](#recipe-price)

* [Gem Price](#gem-price)


<a id="type-list"></a>Type List
-------------------------------
### Arguments
```
/api/{version}/{format}/types
* {version} - see the section about Version
* {format}  - see the section about Formats
```

### Notes
Results are cached server side for up to 24 hours  
Subtypes start their IDs from 0, for every top level type, following ArenaNet's design ;)

### Response
```json
{
"results" : [
    {
        "id"       : 1,
        "name"     : "Armor",
        "subtypes" : [
            {
                "id"       : 1,
                "name"     : "Coat",
            },
            {
                "id"       : 2,
                "name"     : "Gloves",
            }
        ]
    },
    { /* type #2 */ },
    { /* type #3 */ },
    { /* etc ... */ }
]
}
```


<a id="type-list"></a>Discipline List
-------------------------------------
### Arguments
```
/api/{version}/{format}/disciplines
* {version} - see the section about Version
* {format}  - see the section about Formats
```

### Notes
Results are cached server side for up to 24 hours  

### Response
```json
{
"results" : [
    {
        "id"       : 1,
        "name"     : "Armorsmith",
    },
    { /* discipline #2 */ },
    { /* discipline #3 */ },
    { /* etc ... */ }
]
}
```


<a id="type-list"></a>Rarity List
---------------------------------
### Arguments
```
/api/{version}/{format}/rarities
* {version} - see the section about Version
* {format}  - see the section about Formats
```

### Notes
Results are cached server side for up to 24 hours  

### Response
```json
{
"results" : [
    {
        "id"       : 1,
        "name"     : "Common",
    },
    {
        "id"       : 1,
        "name"     : "Fine",
    },
    { /* discipline #3 */ },
    { /* discipline #4 */ },
    { /* etc ... */ }
]
}
```


<a id="item-list"></a>Item List
-------------------------------
### Arguments
```
/api/{version}/{format}/items/{type}/{page}
* {version} - see the section about Version
* {format}  - see the section about Formats
* {type}    - either an ID of a top level type or use *all*
* {page}    - page offset
```

### Notes
Results are cached server side for up to 24 hours

### Response
```json
{
"count"     : 100,
"page"      : 1,
"last_page" : 24,
"results"   : [
    { /* item #1 - same output as from the item data call */ },
    { /* item #2 */ },
    { /* item #3 */ },
    { /* etc ... */ }
]
}
```


<a id="item-list"></a>Item Listings
-----------------------------------
### Arguments
```
/api/{version}/{format}/listings/{{dataId}/{sell-or-buy}/{page}
* {version}     - see the section about Version
* {format}      - see the section about Formats
* {dataId}      - the ID of the item you want to retrieve listings for
* {sell-or-buy} - weither you want the sell or the buy listings, use singular and lowercase: sell or buy
* {page}        - page offset
```

### Notes
Results are cached server side for up to 15 minutes  
Item listings are crawled depending on their priority, some are crawled every 15 minutes, other less often, this influences the freshness of this data ofcourse!  

the date/time is in UTC and also contains the ' UTC' suffix, most languages should be able to flawlessly parse this, if not, strip it off ;)


### Response
```json
{
"sell-or-buy" : "sell",
"count"       : 100,
"page"        : 1,
"last_page"   : 3,
"results"     : [
    {
        "listing_datetime" : "YYYY-MM-DD HH:II:SS UTC",
        "unit_price"       : 23,
        "quantity"         : 7868,
        "listings"         : 11
    },
    { /* listing #2 */ },
    { /* listing #3 */ },
    { /* etc ... */ }
]
}
```
