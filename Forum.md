# esix.forum #

The forum module contains a class and functions related to forum threads and posts.
----

## Functions ##
```
#!python
esix.forum.recent()
```
Fetch the 30 most recent forum threads.  
Returns a generator of `Thread` objects.  

----

## Post class ##
```
#!python
esix.forum.Post(post_id=None, post_data=None)
```
Creates an instance of a forum post.  
`post_id` (int) - The ID number for a forum post. If provided, the library will query the site for the post and automatically populate the object's fields with the correct data.  
`post_data` (dict) - If provided, will generate a `Post` object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch post information, then any extra data passed will overwrite server-fetched data. For example, `esix.forum.Post(1234, {'id':4321})` will result in an object containing all of the data for forum post #1234, but an `id` of 4321.

```
#!python
fp.dump_data()
```
Dump all locally-stored post data as a `dict`.


### Properties ###
Assuming a `Post` object assigned to variable **fp**.  
`fp.id` - The post's ID number.  
`fp.creator` - The username of the post author.  
`fp.creator_id` - The user ID of the post author.  
`fp.parent_id` - The ID of the post's parent thread, if any.  
`fp.title` - The title of the post.  
`fp.body` - The text body of the post.  
`fp.url` - The site URL for the post.  
`fp.parent` - A `Thread` object for the post's parent thread.

----

## Thread class ##
```
#!python
esix.forum.Thread(thread_id=None, thread_data=None)
```
Creates an instance of a forum thread.  
`thread_id` (int) - The ID number for a forum thread. If provided, the library will query the site for the thread and automatically populate the object's fields with the correct data.  
`thread_data` (dict) - If provided, will generate a `Thread` object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch thread information, then any extra data passed will overwrite server-fetched data. For example, `esix.forum.Thread(1234, {'id':4321})` will result in an object containing all of the data for forum thread #1234, but an `id` of 4321.

```
#!python
ft.dump_data()
```
Dump all locally-stored thread data as a `dict`.

```
#!python
ft.get_reply(index)
```
Get a reply `Post` object by index, None if it does not exist.

```
#!python
ft._load_replies()
```
Loads all replies to the thread and stores them in the object. This method is automatically called when the object is created, and should not be called directly.


### Properties ###
Assuming a `Thread` object assigned to variable **ft**.  
`ft.id` - The thread's ID number.  
`ft.creator` - The username of the thread's creator.  
`ft.creator_id` - The user ID of the thread's creator.  
`ft.title` - The title of the post.  
`ft.body` - The text body of the op post.  
`ft.url` - The site URL for the thread.  
`ft.num_replies` - The number of replies made to this thread.  
`ft.replies` - A generator of `Post` objects for replies to the thread.  