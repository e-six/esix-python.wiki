# esix.user #

The user module contains a class and functions related to site users.
----

## Functions ##
```
#!python
esix.user.login(username, password)
```
Attempt to login to the site, store credentials for later use if successful.  
`username` (str) - Your username.  
`password` (str) - Your password.  
This function passes the entered username and password through to the site's login API. If login is successful, a password hash is returned and stored for use in other functions that require authentication. Your plaintext password is never stored anywhere.  
Returns a `User` object with your data on success, throws APILoginError on failure.

----
```
#!python
esix.user.search(user_id)
```
Search the site for users by ID or username.  
`user_id` (int or str) - The ID number or username of the user to search for.  
Returns a generator of `User` objects for matching users.

----

## User class ##
```
#!python
esix.user.User(user_id=None, user_data=None)
```
Creates an instance of a user object.  
`user_id` (int) - The user's ID number. If provided, the library will query the site for the user and automatically populate the object's fields with the correct data.  
`user_data` (dict) - If provided, will generate a `User` object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch user information, then any extra data passed will overwrite server-fetched data. For example, `esix.user.User(1234,{'id':4321})` will result in an object containing all of the data for user #1234, but an `id` of 4321.  

```
#!python
u.dump_data()
```
Dump all locally-stored user data as a `dict`. This does not include tag history or flag history.


### Properties ###
Assuming a `User` object assigned to variable **u**.  
`u.id` - The user's ID number.  
`u.name` - The user's username.  
`u.level` - The user's site level.  
`u.created_at` - A formatted string of the user's join date.  
`u.blacklisted` - **INACTIVE:** Returned a `list` of tag groups that the user has blacklisted. Functionality has since been removed from the API, now returns `None`.  
`u.subscriptions` - A `dict` of tag subscriptions for the user.  
`u.url` - The site URL for the user's profile.  
`u.tag_history` - A generator of `dict`s for tag changes made by the user.  
`u.flag_history` - A generator of `dict`s for flags made by the user.