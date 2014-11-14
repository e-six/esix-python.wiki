# esix.errors #

A list of all exceptions that may be raised through usage of this library.
----

`errors.APIException` - Base class for all API exceptions.  
`errors.JSONError` - Error caused during JSON parsing, generally due to incorrect JSON format.  
`errors.APIError` - An error caused during any interaction with the server. May signify a problem with the server, or user's connection.  
`errors.APIGetError` - Error while fetching the requested page.  
`errors.APIPostError` - Error while posting data to a page.  
`errors.APILoginError` - An error occured attempting to log in. Either the credentials were incorrect or the server is unreachable.  
`errors.APIUnauthorizedError` - The apptempted operation requires the user to either be logged in, or have higher permissions.  
`errors.SiteLoadError` - The server responded with a "The site is under heavy load" error.  
`errors.PostError` - Error trying to retrieve post information.  
`errors.PostNotFoundError` - The requested post could not be found.  
`errors.BadPostError` - A post object is not structured correctly, or data is missing.  
`errors.PoolError` - Error trying to retrieve pool information.  
`errors.PoolNotFoundError` - The requested pool could not be found.  
`errors.BadPoolError` - A pool object is not structured correctly, or data is missing.  
`errors.CommentError` - Error trying to retrieve comment information.  
`errors.CommentNotFoundError` - The requested comment could not be found.  
`errors.BadCommentError` - A comment object is not structured correctly, or data is missing.  
`errors.UserError` - Error trying to retrieve user information.  
`errors.UserNotFoundError` - The requested user could not be found.  
`errors.BadUserError` - A user objct is not structured correctly, or data is missing.  
`errors.TagError` - Error trying to retrieve tag information.  
`errors.TagNotFoundError` - The requested tag could not be found.  
`errors.BadTagError` - A tag objct is not structured correctly, or data is missing.  
`errors.TakedownError` - Error trying to retrieve takedown information.  
`errors.TakedownNotFoundError` - The requested takedown could not be found.  
`errors.BadTakedownError` - A takedown object is not structured correctly, or data is missing.  
`errors.ForumError` - Error trying to retrieve forum post/thread information.  
`errors.ForumPostNotFoundError` - The requested forum post cannot be found.  
`errors.BadForumPostError` - A forum post object is not structured correctly, or data is missing.  
`errors.TicketError` - Error trying to retrieve ticket information.  
`errors.TicketNotFoundError` - The requested ticket cannot be found.  
`errors.BadTicketError` - A ticket object is not structured correctly, or data is missing.  
`errors.FileError` - An error occured during the handling of local files.  
`errors.FileNotFoundError` - The requested file could not be found.  
`errors.FileDownloadError` - The requested image could not be downloaded.