# esix.tag #

The tag module contains a class and functions related to site tags.
----

## Functions ##
```
#!python
esix.tag.all_tags(page=1, limit=2)
```
Fetch all site tags.  
`page` (int) - The page to begin on, assuming 50 tags per page.  
`limit` (int) - The maximum number of pages to search.  
Returns a generator of `Tag` objects.  
**Note:** This function currently does not work as the `page` parameter is not correctly interpreted by e621's API.

----

## Tag class ##
```
#!python
esix.tag.Tag(tag_id=None, tag_data=None)
```
Creates an instance of a tag.  
`tag_id` (int) - The ID number for a tag. If provided, the library will query the site for the tag and automatically populate the object's fields with the correct data.  
`tag_data` (dict) - If provided, will generate a `Tag` object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch tag information, then any extra data passed will overwrite server-fetched data. For example, `esix.tag.Tag(1234,{'id':4321})` will result in an object containing all of the data for tag #1234, but an `id` of 4321.

```
#!python
t.dump_data()
```
Dump all locally-stored tag data as a `dict`. This does not include the result of type_str or related tags.


### Properties ###
Assuming a `Tag` object assigned to variable **t**.  
`t.id` - The tag's ID number.  
`t.name` - The tag's name.  
`t.ambiguous` - Boolean value for whether or not the tag is marked as ambiguous.  
`t.type` - The tag's type: general, artist, copyright, character, species.  
`t.type_int` - The tag's integer representation of its type: 0(general), 1(artist), 3(copyright), 4(character), 5(species).  
`t.count` - The number of occurrences of this tag. Updated on the site at unknown intervals so may not be completely accurate.  
`t.related` - A generator of `Tag` objects for tags related to this one.