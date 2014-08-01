# esix.pool #

The pool module contains a class and functions related to site pools.
----

## Functions ##
```
#!python
esix.pool.search(title='', limit=5)
```
Search the site's image pools by name.  
`title` (str) - The whole or partial pool name. Omit to return all pools.  
`limit` (int) - Maximum number of pages of results to return, 20 results per page.  
Returns a generator of `Pool` objects for pools matching the query.

----
```
#!python
esix.pool.recent()
```
Fetch the 20 most recently-updated pools on the site.  
Returns a generator of 20 `Pool` objects.

----

## Pool class ##
```
#!python
esix.pool.Pool(pool_id=None, pool_data=None)
```
Creates an instance of a pool object.  
`pool_id` (int) - The ID number for a pool. If provided, the library will query the site for the pool and automatically populate the object's fields with the correct data.  
`pool_data` (dict) - If provided, will generate a `Pool` object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch pool information, then any extra data passed will overwrite server-fetched data. For example, `esix.pool.Pool(1234,{'id':4321})` will result in an object containing all of the data for pool #1234, but an `id` of 4321.  

```
#!python
pl.dump_data()
```
Dump all locally-stored pool data as a `dict`. This does not include the list of posts.


### Properties ###
Assuming a `Pool` object assigned to variable **pl**.  
`pl.id` - The pool's ID number.  
`pl.name` - The pool's name.  
`pl.name_normal` - A formatted version of the pool's name (capitalized and underscores replaced with spaces).  
`pl.user_id` - The user ID of the pool's creator.  
`pl.created_at` - A `dict` of information on the pool's creation time.  
`pl.updated_at` - A `dict` of information on the pool's last update time.  
`pl.post_count` - The number of posts in the pool.  
`pl.is_public` - Boolean value for whether or not the pool is marked as public.  
`pl.is_active` - Boolean value for whether or not the pool is active.  
`pl.description` - The pool's text description.  
`pl.url` - The site URL for the pool.  
`pl.posts` - A generator of `Post` objects containing the pool's posts.