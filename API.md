# esix.api #

The API module provides some base functions for making API calls. This documentation is provided for reference purposes, though this module and its functions should never be called directly.
----

```
#!python
esix.api._get_page(url)
```
Fetch the content from a given web URL.  
`url` (str) - The URL to fetch.  
Returns an HTTPresponse from the server, raises `errors.APIGetError` on failure.

```
#!python
esix.api._post_data(data, url)
```
Send data to the given url via the POST method. 
`data` (dict or tuple) - The data to send, either in the format of `{'key': 'value'}` or `('key', 'value')`.  
`url` (str) - The URL to post to.  
Returns an HTTPresponse from the server, raises `errors.APIPostError` on failure.

```
#!python
esix.api._get_data_obj(page)
```
Reads the content of a given JSON-encoded HTTPResponse and parses it into a python object.  
`page` (HTTPResponse) - The URL to fetch.  
Returns a `dict` or `list` on success, raises `errors.JSONError` on failure.

```
#!python
esix.api._fetch_data(url)
```
Fetches a JSON-encoded page's content, then parses it. This is equivalent to running _get_data_obj() on the result of _get_page()  
`url` (str) - The URL to fetch.  
Returns a `dict` or `list` on success, raises `errors.APIGetError` or `errors.JSONError` on failure.