API v0.9
========


<a id="errors"></a>Errors
-------
Atm I'm focusing on getting out as much functionality, error reporting is done by returning a 404 error.  
Make sure you check those headers!!


<a id="version"></a>Version
-------
To be able to maintain backwards compatibility all API methods contain a {version} parameter, 
the following document describes how the API behaves when using **v0.9** as version.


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

### Result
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

### Result
```json
{
"count"     : "10",
"page"      : "1",
"last_page" : "24",
"results"   : [
    { /* item #1 - same output as from the item data call */ },
    { /* item #2 */ },
    { /* item #3 */ },
    { /* etc ... */ }
]
}
```
