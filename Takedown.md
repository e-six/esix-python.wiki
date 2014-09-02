# esix.takedown #

The takedown module contains a class for submitted takedown requests.
----

## Takedown class ##
```
#!python
esix.takedown.Takedown(takedown_id=None, takedown_data=None)
```
Creates an instance of a takedown object.  
`takedown_id` (int) - The takedown's ID number. If provided, the library will query the site for the takedown request and automatically populate the object's fields with the correct data.  
`takedown_data` (dict) - If provided, will generate a `Takedown` object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch user information, then any extra data passed will overwrite server-fetched data. For example, `esix.takedown.Takedown(1234,{'id':4321})` will result in an object containing all of the data for takedown #1234, but an `id` of 4321.  

```
#!python
td.dump_data()
```
Dump all locally-stored takedown data as a `dict`.


### Properties ###
Assuming a `Takedown` object assigned to variable **td**.  
`td.id` - The takedowns's ID number.  
`td.source` - The source posted by the takedown submitter. Usually a link to their gallery or other location providing reason behind the request.  
`td.status` - The current status of the takedown, 'approved' 'denied' or 'pending'.  
`td.email` - The takedown submitter's email.  
`td.created_at` - A time object for when the request was submitted.  
`td.updated_at` - A time object for the last time the request was modified.  
`td.reason` - The posted reason for submitting the takedown request, as given by the submitter.  
`td.notes` - Any admin/moderator's comments on the request.  
`td.approver` - The user ID of the request's approver if it has been approved, None if not.  
`td.vericode` - A unique code used to verify the takedown request.  
`td.ip_addr` - The IP address of the request's submitter.  
`td.hidereason` - Whether or not the submitter chose to publicly hide the reason for the request.  
`td.delposts` - A list of IDs for posts that were approved for deletion.  
`td.posts` - A list of IDs for posts that were denied and remain undeleted.  
`td.url` - The site URL for the takedown.  