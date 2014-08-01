# esix.comment #

The comment module contains a class and functions related to site comments.
----

## Functions ##
```
#!python
esix.comment.recent()
```
Fetch the 25 most recent comments made site-wide.  
Returns a generator of `Comment` objects.

----

## Comment class ##
```
#!python
esix.comment.Comment(comment_id=None, comment_data=None)
```
Creates an instance of a comment object.  
`comment_id` (int) - The ID number for a comment. If provided, the library will query the site for the comment and automatically populate the object's fields with the correct data.  
`comment_data` (dict) - If provided, will generate a `Comment` object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch comment information, then any extra data passed will overwrite server-fetched data. For example, `esix.comment.Comment(1234,{'id':4321})` will result in an object containing all of the data for comment #1234, but an `id` of 4321.

```
#!python
c.submit()
```
Post this comment's data to the site. Only `post_id` and `body` need to be defined in order to post, and you must first be logged in.  
**Note:** This function has not yet been tested and currently will throw an exception until further testing has happened.  

```
#!python
c.dump_data()
```
Dump all locally-stored comment data as a `dict`.


### Properties ###
Assuming a `Comment` object assigned to variable **c**.  
`c.id` - The comment's ID number.  
`c.creator_id` - The user ID of the comment's author.  
`c.creator` - The username of the comment's author.  
`c.post_id` - The ID number of the post the comment was made on.  
`c.created_at` - A formatted string of the comment's post time.  
`c.body` - The comment's full text.  
`c.score` - The comment's score (upvotes - downvotes).  
`c.url` - The site URL for the comment.  