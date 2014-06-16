# Basic Usage
Everything in this library centers around the six main modules, `post`, `tag`, `comment`, `pool`, `user`, and `takedown`. Each of these modules contains a class of the same name and some general functions. For example, to fetch the ten most recent posts made:
```
#!python
import esix
for p in esix.post.recent_posts(limit=10):
    print('#' + str(p.id) + ' by ' + p.author)
```

Returns
```
#123456 by some_username
#123455 by some_username
#123454 by some_other_username
#123453 by some_username
#123452 by some_username
#123451 by some_third_username
#123450 by some_username
#123449 by some_username
#123448 by yet_another_username
#123447 by some_username
```

Most functions make use of generators in order to decrease the number of server requests. You can iterate through these results like you would any standard list.

----
## Modules
A complete list of included modules and their related functions and classes.

* [[Post]]
* [[Tag]]
* [[Comment]]
* [[Pool]]
* [[User]]
* [[Takedown]]
* [[Forum]]
* [[File]]
* [[Config]]
* [[Errors]]
* [[API]]