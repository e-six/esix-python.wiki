# esix.config #

The config module contains all global configuration for the library. Generally you won't have the need to change these parameters.

`BASE_URL` - The base URL to use in all API calls. This of course is set to 'https://e621.net/' by default, but if you want to use it with a similar Danbooru-based site, changing the URL here will change it library-wide. Be sure to include the trailing slash, and even then no guarantee is made that any other URL will work.  
`USER_AGENT` - The user agent string to send when making API calls. This is necessary for some websites as they may block specific or unknown user agents from accessing the site. E621 likely does not have such measures in place but the configuration is there just in case.  
`USERNAME` - This string holds your username once you log in via `user.login()`. Normally there is no need to change this but if you want to use user functions without having to call `user.login()` you can enter your username here.  
`PASSWORD` - As with username, this field is populated upon logging in. If you save your password hash you may also enter it here to avoid having to log in manually. **NOTE:** Do not enter your plaintext password in this field, only your hashed password. This can be obtained by calling `user.login()` and then accessing `config.PASSWORD`.