# Dynamic Version Salts

Quick Cache stores its cache files for each page of your site based on the `PROTOCOL://HOST/URI` that it's caching. For more information about how Quick Cache builds its cache files, please read [Branched Cache Structure](https://github.com/WebSharks/Quick-Cache/wiki/Branched-Cache-Structure). Understanding how Quick Cache builds cache files is a prerequisite to understanding how Version Salts are added to the mix.

## What is a 'Version Salt'?

A *Version Salt* gives you the ability to dynamically create multiple variations of the cache, and those dynamic variations will be served on subsequent visits; e.g. if a visitor has this cookie (of a certain value) they will see pages which were cached with this version (i.e. w/ this Version Salt). A Version Salt could be anything.

For example, if you wanted to maintain a separate cache file for visitors who came to your site with an iPhone, you could detect the User-Agent String using the PHP `$_SERVER['HTTP_USER_AGENT']` superglobal and tell Quick Cache to create a separate version of the cache specifically for iPhone users.

Let's say you have the following cache file served to regular users for a post called "Sample Post":

```
cache/http/example-com/2014/05/sample-post.html
```

An 'iPhone' version of the cache could be created (in addition to the above cache file) here:

```
cache/http/example-com/2014/05/sample-post.v/iPhones.html
```

You can see here that a subdirectory is created by appending `.v` to the last part of the permalink. Inside that subdirectory, we store the cache file generated for version salt (in this case, the cache file for our visitors using an iPhone: `iPhones.html`). This works the same way as [Logged-In User Caching](https://github.com/WebSharks/Quick-Cache/wiki/Logged-In-User-Caching).

If our Version Salt was something more dynamic, such as the value of `$_COOKIE['my_cookie']` (see below), then each version of the cache for a given page would be stored inside the `[permalink].v` subdirectory:

```
cache/http/example-com/2014/05/sample-post.v/fad971e7f6b13790c4e63170f474c24c.html
cache/http/example-com/2014/05/sample-post.v/9f630ce8001d6de06a226826cdc966ac.html
cache/http/example-com/2014/05/sample-post.v/9507b452aa108be81692e68f800b8f08.html
```

(This example assumes the contents of `$_COOKIE['my_cookie']` is an MD5.)

## Using PHP to generate the version salt

The above iPhone User-Agent string example would require detecting if the visitor is using an iPhone to visit your site. To do that, the following PHP ternary expression could be placed inside the Version Salt field (*Dashboard → Quick Cache → Plugin Options → Dynamic Version Salt*):

```php
((preg_match('/iPhone/i', $_SERVER['HTTP_USER_AGENT'])) ? 'iPhones' : '')
```

That checks if `iPhone` is found in the `$_SERVER['HTTP_USER_AGENT']` superglobal. If it's found, then `iPhones` is used for the Version Salt. If it's not found, then blank is returned (`''`) and no version salt is used (i.e. requests are cached [normally](https://github.com/WebSharks/Quick-Cache/wiki/Branched-Cache-Structure)).

### What else can be a 'Version Salt'?

A Version Salt can be a single variable like `$_COOKIE['my_cookie']`, or it can be a combination of multiple variables, like `$_COOKIE['my_cookie'].$_COOKIE['my_other_cookie']`. (When using multiple variables, please separate them with a dot, as shown in the example.)

Using `$_COOKIE['my_cookie']` would create multiple cached versions of each page; based on the value of `$_COOKIE['my_cookie']`. If `$_COOKIE['my_cookie']` was empty, then just `PROTOCOL://HOST/URI` are used (see [Branched Cache Structure](https://github.com/WebSharks/Quick-Cache/wiki/Branched-Cache-Structure)). 

In this way, a Version Salt gives you the ability to dynamically create multiple variations of the cache, and those dynamic variations will be served on subsequent visits; e.g. if a visitor has this cookie (of a certain value) they will see pages which were cached with this version (i.e. with this Version Salt).