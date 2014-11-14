# esix.post #

The post module contains a class and functions related to site posts.
----

## Functions ##
```
#!python
esix.post.recent(limit=75)
```
Fetch the most recent posts made on the site.  
`limit` (int) - specifies the maximum number of posts to fetch, up to a hard limit of 100. Default is 75.  
Returns a generator of `Post` objects.

----
```
#!python
esix.post.search(query, limit=75)
```
Run a search and return the resulting images.  
`query` (str) - The string of tags to search for, separate tags by spaces and words within individual tags with underscores.  
`limit` (int) - The maximum number of posts to fetch, 0 to fetch all matching posts. Default is 75.  
Returns a generator of `Post` objects.

----
```
#!python
esix.post.popular_by_day(year=None, month=None, day=None)
```
Get the highest-rated posts for a single day.  
`year` (int) - The year of the date to search.  
`month` (int) - The month of the date to search.  
`day` (int) - The day to search.  
Returns a generator of `Post` objects.  
**Note:** If you do not specify all three parameters, the function will default to returning popular posts for today.

----
```
#!python
esix.post.popular_by_week(year=None, month=None, day=None)
```
Get the highest-rated posts over a one-week period.  
`year` (int) - The year of the week to search.  
`month` (int) - The month of the week to search.  
`day` (int) - The day of the start of the week.  
Returns a generator of `Post` objects.  
**Note:** If you do not specify all three parameters, the function will default to returning popular posts for this week.

----
```
#!python
esix.post.popular_by_month(year=None, month=None)
```
Get the highest-rated posts over a one-month period.  
`year` (int) - The year to search.  
`month` (int) - The month to search.  
Returns a generator of `Post` objects.  
**Note:** If you do not specify both parameters, the function will default to returning popular posts for this month.

----
```
#!python
esix.post.from_file(dir, filename)
```
Generate a Post object based on locally-stored information for a file. Will search for a ".metadata" subdirectory and find the metadata file matching the requested file's MD5 hash.  
`dir` (str) - The directory in which the file is stored.  
`filename` (str) - The name of the file.

----

## Post class ##
```
#!python
esix.post.Post(post_id=None, post_data=None)
```
Creates an instance of a post.  
`post_id` (int) - The ID number for a post. If provided, the library will query the site for the post and automatically populate the object's fields with the correct data.  
`post_data` (dict) - If provided, will generate a Post object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch post information, then any extra data passed will overwrite server-fetched data. For example, `esix.post.Post(1234,{'id':4321})` will result in an object containing all of the data for post #1234, but an `id` of 4321.

```
#!python
p.vote_post(vote)
```
Upvote or downvote the post.  
`vote` (int) - Must be 1 for an upvote or -1 for a downvote.  
Returns `True` if the vote was successful, `False` otherwise.  
**Note:** This function is not yet fully implemented and will not run as of now.

```
#!python
p.dump_data()
```
Dump all locally-stored post data as a `dict`. This does not include favorited users, tag history, flag history or comments.

```
#!python
p.download(dest, name_format, overwrite, write_metadata)
```
Downloads the post to the user's machine.  
`dest` (str) - Where to download the post. Default is the current directory.  
`name_format` (str) - The format to follow in naming the file. Any data of the Post object can be inserted in braces. Default is "{md5}.{file_ext}".  
`overwrite` (bool) - Whether or not to overwrite any existing file with the same name.  
`write_metadata` (bool) - Whether or not to download the post's metadata as well. If `True`, will store the metadata in a subdirectory called ".metadata".

```
#!python
p.download_metadata(dest, comments, pretty)
```
Download's the post's metadata locally.  
`dest` (str) - The location to download the metadata to. Will be created if it does not exist.  
`comments` (bool) - Whether to fetch and include the post's comments in the file. Default False.  
`pretty` (bool) - Whether or not to "pretty-print" the data to the file (properly indents data, and sorts the keys alphabetically). Default False.

### Properties ###
Assuming a `Post` object assigned to variable **p**.  
`p.id` - The ID number of the post.  
`p.author` - The username of the uploader.  
`p.creator_id` - The user ID of the uploader.  
`p.created_at` - When the post was created.  
`p.status` - The status of the post: active, flagged, pending, deleted.  
`p.source` - The post's first listed source.  
`p.sources` - A list of the post's sources.  
`p.tags` - A list of the post's tags.  
`p.description` - The post's description, defined by the uploader.  
`p.score` - The post's numerical score (upvotes - downvotes).  
`p.rating` - The post's rating: e, q, s.  
`p.parent_id` - The post's parent's ID, if it has one.  
`p.has_children` - Boolean value of whether or not the post has any listed child posts.  
`p.children` - A list of IDs of the post's child posts.  
`p.has_notes` - Boolean value of whether or not the post has any notes.  
`p.has_comments` - Boolean value of whether or not the post has any comments.  
`p.md5` - The md5 checksum for the post's image.  
`p.file_url` - Direct URL to the image/flash file.  
`p.file_ext` - The extension of the uploaded file.  
`p.file_size` - The size of the file, in byes.  
`p.width` - The width of an image file.  
`p.height` - The height of an image file.  
`p.sample_url` - Direct URL to a scaled-down sample image.  
`p.sample_width` - Width of the scaled-down image.  
`p.sample_height` - Height of the scaled-down image.  
`p.preview_url` - Direct URL to the post's preview thumbnail.  
`p.preview_width` - Width of the thumbnail.  
`p.preview_height` - Height of the thumbnail.  
`p.url` - The site URL for the post.  
`p.favorited_users` - A generator of `User` objects for users who have favorited the post.  
`p.tag_history` - A generator of `dict`s, each being a change to the post's tags.  
`p.flag_history` - A generator of `dict`s, each being a flag applied to the post.  
`p.comments` - A generator of `Comment` objects associated with the post.