This pages describes the different queries that can be performed to retrieve information from the music library.

Item     | Value
---------|-------------------------------------------------
Endpoint | [[Content directory endpoint|Generel-Structure]]
Action   | [[Browse action|Generel-Structure]]             

# XML body

The generel structure of the XML body is as listed below.

```xml
<u:Browse xmlns:u="urn:schemas-upnp-org:service:ContentDirectory:1">
  <ObjectID>{search}</ObjectID>
  <BrowseFlag>BrowseDirectChildren</BrowseFlag>
  <Filter>dc:title,res,dc:creator,upnp:artist,upnp:album,upnp:albumArtURI</Filter>
  <StartingIndex>{start}</StartingIndex>
  <RequestedCount>{max_items}</RequestedCount>
  <SortCriteria></SortCriteria>
</u:Browse>
```

The values in {} are the ones that should be replaced when creating the request, where:

Variable  | Value
----------|------
search    | The string that describes the search type, [[see below|Music-Library-Information#Search-Types]]
start     | The stating number of the returned items (zero based)
max_items | The maximum number of items returned. Note the unit may limit the returned values to a smaller number, presumably due to communication size issues.

# Search Types

The supported search types are listed in the table below

Search string | Returns
--------------|--------
A:            | 
A:ARTIST      |
A:ALBUMARTIST |
A:ALBUM       |
A:GENRE       |
A:COMPOSER    |
A:TRACKS      |
A:PLAYLISTS   |
