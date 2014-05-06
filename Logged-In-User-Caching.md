## Logged-In User Caching

*Note: If you haven't yet read [Branched Cache Structure](https://github.com/WebSharks/Quick-Cache/wiki/Branched-Cache-Structure), please read that before reading this article.*

If you have *Dashboard → Quick Cache → Plugin Options → Logged-In Users* set to `Yes (maintain separate cache)`, then Quick Cache will maintain a separate cache file for each logged in user.

For example, let's say a user with User ID `42` logs in views a post called "Sample Post": `http://example.com/2014/05/sample-post/`. 

In this scenario, if Quick Cache doesn't find an existing cache file for this user, a new one will be generated, specifically for this user, at the following location:

```
wp-content/cache/quick-cache/cache/http/example-com/2014/05/sample-post.u/42.html
```

You can see here that a new subdirectory (`/sample-post.u/`) was created by appending `.u` to the last part of the permalink. Inside that subdirectory, we'll have the cache file generated for each user (in this case, the cache file for our user with User ID `42` has a "Sample Post" cache file called `42.html`).

The `/sample-post.u/` subdirectory will contain the cache files for each logged-in user who visits that post and each user will be served their own, separate cache file. 

Visitors who are not logged in will be served the `sample-post.html` cache file (as explained in [Branched Cache Structure](https://github.com/WebSharks/Quick-Cache/wiki/Branched-Cache-Structure)).