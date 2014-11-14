# esix.ticket #

The ticket module contains a class and functions related to submitted tickets.
----

## Functions ##
```
#!python
esix.ticket.recent(page=1, limit=2)
```
Fetch recently submitted tickets.  
`page` (int) - The page to begin on, assuming 24 tickets per page.  
`limit` (int) - The maximum number of pages to search.  
Returns a generator of `Ticket` objects.  

----

## TIcket class ##
```
#!python
esix.ticket.Ticket(ticket_id=None, ticket_data=None)
```
Creates an instance of a ticket.  
`ticket_id` (int) - The ID number for a ticket. If provided, the library will query the site for the ticket and automatically populate the object's fields with the correct data.  
`ticket_data` (dict) - If provided, will generate a `Ticket` object using existing data, the values of the dictionary are simply passed into the object.  
**Note:** If both parameters are provided, the database will first poll the site and fetch ticket information, then any extra data passed will overwrite server-fetched data. For example, `esix.ticket.Ticket(1234,{'id':4321})` will result in an object containing all of the data for ticket #1234, but an `id` of 4321.

```
#!python
tk.dump_data()
```
Dump all locally-stored ticket data as a `dict`.


### Properties ###
Assuming a `Ticket` object assigned to variable **tk**.  
`tk.id` - The ticket's ID number.  
`tl.type` - The ticket's type: [ticket types]  
`tk.status` -  
`tk.user` - The ID number of the user who submitted the ticket.  
`tk.username` - The username of the user who submitted the ticket.  
`tk.created_at` -  
`tk.updated_at` -  
`tk.reason` - The reason for submitting the ticket, if applicable.  
`tk.desired_username` - For name change tickets, the name the user wishes to change to.  
`tk.oldname` - For name change tickets, the user's old name.  
`tk.reported_comment` - For comment complaints, the ID of the offending comment.  
`tk.handled_by` - The ID number of the user who handled the ticket, if applicable.  
`tk.handled_by_name` - The username of the user who handled the ticket, if applicable.  
`tk.reported_forum` - For forum complaints, the ID of the offending forum post.  
`tk.response` - The comment left by the ticket handler.  