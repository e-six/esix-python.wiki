# esix.post #

The post module contains a class and functions related to site posts.
----

## Functions ##
```
#!python
esix.post.recent_posts(limit=75)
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
esix.post.Post().vote_post(vote)
```
Upvote or downvote the post.  
`vote` (int) - Must be 1 for an upvote or -1 for a downvote.  
Returns `True` if the vote was successful, `False` otherwise.  
**Note:** This function is not yet fully implemented and will not run as of now.


### Properties ###
`esix.post.Post().id` - The ID number of the post.  
`esix.post.Post().author` - The username of the uploader.  
`esix.post.Post().creator_id` - The user ID of the uploader.  
`esix.post.Post().created_at` - When the post was created.  
`esix.post.Post().status` - The status of the post: active, flagged, pending, deleted.  
`esix.post.Post().source` - The post's first listed source.  
`esix.post.Post().sources` - A list of the post's sources.  
`esix.post.Post().tags` - A list of the post's tags.  
`esix.post.Post().description` - The post's description, defined by the uploader.  
`esix.post.Post().score` - The post's numerical score (upvotes - downvotes).  
`esix.post.Post().rating` - The post's rating: e, q, s.  
`esix.post.Post().parent_id` - The post's parent's ID, if it has one.  
`esix.post.Post().has_children` - Boolean value of whether or not the post has any listed child posts.  
`esix.post.Post().children` - A list of IDs of the post's child posts.  
`esix.post.Post().has_notes` - Boolean value of whether or not the post has any notes.  
`esix.post.Post().has_comments` - Boolean value of whether or not the post has any comments.  
`esix.post.Post().md5` - The md5 checksum for the post's image.  
`esix.post.Post().file_url` - Direct URL to the image/flash file.  
`esix.post.Post().file_ext` - The extension of the uploaded file.  
`esix.post.Post().file_size` - The size of the file, in byes.  
`esix.post.Post().width` - The width of an image file.  
`esix.post.Post().height` - The height of an image file.  
`esix.post.Post().sample_url` - Direct URL to a scaled-down sample image.  
`esix.post.Post().sample_width` - Width of the scaled-down image.  
`esix.post.Post().sample_height` - Height of the scaled-down image.  
`esix.post.Post().preview_url` - Direct URL to the post's preview thumbnail.  
`esix.post.Post().preview_width` - Width of the thumbnail.  
`esix.post.Post().preview_height` - Height of the thumbnail.  
`esix.post.Post().favorited_users` - A generator of `User` objects for users who have favorited the post.  
`esix.post.Post().tag_history` - A generator of `dict`s, each being a change to the post's tags.  
`esix.post.Post().flag_history` - A generator of `dict`s, each being a flag applied to the post.
`esix.post.Post().comments` - A generator of `Comment` objects associated with the post.