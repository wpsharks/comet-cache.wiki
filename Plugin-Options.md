![quick-cache-options-header](https://f.cloud.github.com/assets/53005/2091855/8d740fe0-8ea4-11e3-8bf8-d8d5e51a5832.png)

The following options can be found within Quick Cache by visiting **Dashboard → Quick Cache → Plugin Options**. 

### Table of Contents

- [Enable/Disable](#wiki-enabledisable)
- [Deactivation Safeguards](#wiki-deactivation-safeguards)
- [Clearing the Cache](#wiki-clearing-the-cache)* 
- [Directory / Expiration Time](#wiki-directory--expiration-time)
- [Client-Side Cache](#wiki-client-side-cache)
- [Logged-In Users](#wiki-logged-in-users)*
- [GET Requests](#wiki-get-requests)
- [RSS, RDF, and Atom Feeds](#wiki-rss-rdf-and-atom-feeds)
- [URI Exclusion Patterns](#wiki-uri-exclusion-patterns)*
- [HTTP Referrer Exclusion Patterns](#wiki-http-referrer-exclusion-patterns)*
- [User-Agent Exclusion Patterns](#wiki-user-agent-exclusion-patterns)*
- [GZIP Compression](#wiki-gzip-compression)
- [MD5 Version Salt](#wiki-md5-version-salt)*
- [Theme/Plugin Developers](#wiki-themeplugin-developers)
- [Import/Export Options](#wiki-importexport-options)*

** These options are only available in [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/).

---

Enable/Disable
--------------

**Configuration Options:**

- Yes, enable Quick Cache!
- No, disable.

**HUGE Time-Saver:** Approx. 95% of all WordPress sites running Quick Cache, simply enable it here; and that's it :-) **No further configuration is necessary (really).** All of the other options (down below) are already tuned for the BEST performance on a typical WordPress installation. Simply enable Quick Cache here and click "Save All Changes". If you get any warnings please follow the instructions given. Otherwise, you're good . This plugin is designed to run just fine like it is. Take it for a spin right away; you can always fine-tune things later if you deem necessary.

### How Can I Tell Quick Cache is Working?

First of all, please make sure that you've enabled Quick Cache here; then scroll down to the bottom of this page and click "Save All Changes". All of the other options (below) are already pre-configured for typical usage. Feel free to skip them all for now. You can go back through all of these later and fine-tune things the way you like them.

Once Quick Cache has been enabled, **you'll need to log out (and/or clear browser cookies)**. By default, cache files are NOT served to visitors who are logged-in, and that includes you too ;-) Cache files are NOT served to recent comment authors either. If you've commented (or replied to a comment lately); please clear your browser cookies before testing.

**To verify that Quick Cache is working**, navigate your site like a normal visitor would. Right-click on any page (choose View Source), then scroll to the very bottom of the document. At the bottom, you'll find comments that show Quick Cache stats and information. You should also notice that page-to-page navigation is **lightning fast** now that Quick Cache is running; and it gets faster over time!

![db-screenshot](https://f.cloud.github.com/assets/53005/2092872/19b95684-8eb1-11e3-8308-aeb17b7e9417.png)

**Configuration Options:**

- Yes, enable notes in the source code so I can see it's working (recommended).
- No, I don't want my source code to contain any of these notes.

![enable-disable](https://f.cloud.github.com/assets/53005/2092099/9e6667f0-8ea7-11e3-81e2-ec01127a550f.png)

Deactivation Safeguards
-----------------------

### Uninstall on Deactivation; or Safeguard Options?

**Tip:** By default, if you deactivate Quick Cache from the plugins menu in WordPress; nothing is lost. However, if you want to uninstall Quick Cache you should set this to `Yes` and **THEN** deactivate it from the plugins menu in WordPress. This way Quick Cache will erase your options for the plugin, clear the cache, remove the `advanced-cache.php` file, terminate CRON jobs, etc. It erases itself from existence completely.

**Configuration Options:**

- If I deactivate Quick Cache please safeguard my options and the cache (recommended).
- Yes, uninstall (completely erase) Quick Cache on deactivation.

![deactivation-safeguards](https://f.cloud.github.com/assets/53005/2092095/9e4bfca8-8ea7-11e3-9cb4-4f06e115982f.png)

Clearing the Cache
------------------

*This option is only available in [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/).*

### Clearing the Cache (Manually)

![cc-screenshot](https://f.cloud.github.com/assets/53005/2092873/19c51172-8eb1-11e3-946a-fbaee8ffe9ea.png)

Once Quick Cache is enabled, you will find this new option in your WordPress Admin Bar (see screenshot on right). Clicking this button will clear the cache and you can start fresh at anytime (e.g. you can do this manually; and as often as you wish).

Depending on the structure of your site, there could be many reasons to clear the cache. However, the most common reasons are related to Post/Page edits or deletions, Category/Tag edits or deletions, and Theme changes. Quick Cache handles most scenarios all by itself. However, many site owners like to clear the cache manually; for a variety of reasons (just to force a refresh).

**Configuration Options:**

- Yes, enable the "Clear Cache" button in the WordPress admin bar.
- No, I don't intend to clear the cache manually; exclude from admin bar.

### Running the s2Clean Theme by WebSharks?

If s2Clean is installed, Quick Cache can be configured to clear the Markdown cache too (if you've enabled Markdown processing with s2Clean). The s2Clean Markdown cache is only cleared when you manually clear the cache (with Quick Cache); and only if you enable this option here. Note: s2Clean's Markdown cache is extremely dynamic. Just like the rest of your site, s2Clean caches do NOT need to be cleared away at all, as this happens automatically when your content changes. However, some developers find this feature useful while developing their site; just to force a refresh.

**Configuration Options:**

- Yes, if the s2Clean theme is installed; also clear s2Clean-related caches.
- No, I don't use s2Clean; or, I don't want s2Clean-related caches cleared.

### Process Other Custom PHP Code?

If you have other custom routines you'd like to process when the cache is cleared manually, please type your custom PHP code here. The PHP code that you provide is only evaluated when you manually clear the cache (with Quick Cache); and only if the field below contains PHP code. Note: if your PHP code outputs a message (e.g. if you have `echo '<p>My message</p>';`); your message will be displayed along with any other notes from Quick Cache itself. This could be useful to developers that need to clear server caches too (such as APC or memcache).

**Example:**`<?php apc_clear_cache(); echo '<p>Also cleared APC cache.</p>'; ?>`

### Purging the Cache (Automatically)

![ap-screenshot](https://f.cloud.github.com/assets/53005/2092874/19cd1d04-8eb1-11e3-9f4b-3a12f234ecb1.png)

This is built into the Quick Cache plugin; e.g. this functionality is "always on". If you edit a Post/Page (or delete one), Quick Cache will automatically purge the cache file(s) associated with that content. This way a new updated version of the cache will be created automatically the next time this content is accessed. Simple updates like this occur each time you make changes in the Dashboard, and Quick Cache will notify you of these as they occur. Quick Cache monitors changes to Posts (of any kind, including Pages), Categories, Tags, Links, Themes (even Users); and more. Notifications in the Dashboard regarding these detections can be enabled/disabled below.

**Configuration Options:**

- Yes, enable Quick Cache notifications in the Dashboard when changes are detected & one or more cache files are purged automatically.
- No, I don't want to know (don't really care) what Quick Cache is doing behind-the-scene.

### Auto-Purge Designated "Home Page" Too?

On many sites, the Home Page (aka: the Front Page) offers an archive view of all Posts (or even Pages). Therefore, if a single Post/Page is changed in some way; and Quick Cache purges/resets the cache for a single Post/Page, would you like Quick Cache to also purge any existing cache files for the "Home Page"?

**Configuration Options:**

- Yes, if any single Post/Page is purged/reset; also purge the "Home Page".
- No, my Home Page does not provide a list of Posts/Pages; e.g. this is not necessary.

### Auto-Purge Designated "Posts Page" Too?

On many sites, the Posts Page (aka: the Blog Page) offers an archive view of all Posts (or even Pages). Therefore, if a single Post/Page is changed in some way; and Quick Cache purges/resets the cache for a single Post/Page, would you like Quick Cache to also purge any existing cache files for the "Posts Page"?

**Configuration Options:**

- Yes, if any single Post/Page is purged/reset; also purge the "Posts Page".
- No, I don't use a separate Posts Page; e.g. my Home Page IS my Posts Page.

![clearing-the-cache](https://f.cloud.github.com/assets/53005/2092096/9e5eb794-8ea7-11e3-8e40-72a84fd590b6.png)

Directory / Expiration Time
---------------------------

### Cache Directory (Must be Writable; e.g. Permissions `755` or Higher)

This is where Quick Cache will store the cached version of your site. If you're not sure how to deal with directory permissions, don't worry too much about this. If there is a problem, Quick Cache will let you know about it. By default, this directory is created by Quick Cache and the permissions are setup automatically. In most cases there is nothing more you need to do.

```
/example/path/to/web/root/wp-content/cache
```

### Automatic Expiration Time (Max Age)

If you don't update your site much, you could set this to `6 months` and optimize everything even further. The longer the Cache Expiration Time is, the greater your performance gain. Alternatively, the shorter the Expiration Time, the fresher everything will remain on your site. A default value of `7 days` (recommended); is a good conservative middle-ground.

Keep in mind that your Expiration Time is only one part of the big picture. Quick Cache will also purge the cache automatically as changes are made to the site (i.e. you edit a post, someone comments on a post, you change your theme, you add a new navigation menu item, etc., etc.). Thus, your Expiration Time is really just a fallback; e.g. the maximum amount of time that a cache file could ever possibly live.

All of that being said, you could set this to just `60 seconds` and you would still see huge differences in speed and performance. If you're just starting out with Quick Cache (perhaps a bit nervous about old cache files being served to your visitors); you could set this to something like `30 minutes`, and experiment with it while you build confidence in Quick Cache. It's not necessary to do so, but many site owners have reported this makes them feel like they're more-in-control when the cache has a short expiration time. All-in-all, it's a matter of preference .

**Tip:** the value that you specify here MUST be compatible with PHP's `strtotime()` function. Examples: `30 seconds`, `2 hours`, `7 days`, `6 months`, `1 year`.

**Note:** Quick Cache will never serve a cache file that is older than what you specify here (even if one exists in your cache directory; stale cache files are never used). In addition, a WP Cron job will automatically cleanup your cache directory (once daily); purging expired cache files periodically. This prevents a HUGE cache from building up over time, creating a potential storage issue.

![directory-expiration-time](https://f.cloud.github.com/assets/53005/2092098/9e657e26-8ea7-11e3-9586-29d9fe971544.png)

Client-Side Cache
-----------------

### Allow Double-Caching In The Client-Side Browser?

Recommended setting: `No` (for membership sites, very important). Otherwise, `Yes` would be better (if users do NOT log in/out of your site).

Quick Cache handles content delivery through its ability to communicate with a browser using PHP. If you allow a browser to (cache) the caching system itself, you are momentarily losing some control; and this can have a negative impact on users that see more than one version of your site; e.g. one version while logged-in, and another while NOT logged-in. For instance, a user may log out of your site, but upon logging out they report seeing pages on the site which indicate they are STILL logged in (even though they're not â&#128;&#148; that's bad). This can happen if you allow a client-side cache, because their browser may cache web pages they visited while logged into your site which persist even after logging out. Sending no-cache headers will work to prevent this issue.

All of that being said, if all you care about is blazing fast speed and users don't log in/out of your site (only you do); you can safely set this to `Yes` (recommended in this case). Allowing a client-side browser cache will improve speed and reduce outgoing bandwidth when this option is feasible.

**Configuration Options:**

- No, prevent a client-side browser cache (safest option).
- Yes, I will allow a client-side browser cache of pages on the site.

**Tip:** Setting this to `No` is highly recommended when running a membership plugin like s2Member (as one example). In fact, many plugins like s2Member will send `nocache_headers()` on their own, so your configuration here will likely be overwritten when you run such plugins (which is better anyway). In short, if you run a membership plugin, you should NOT allow a client-side browser cache.

**Tip:** Setting this to `No` will NOT impact static content; e.g. CSS, JS, images, or other media. This setting pertains only to dynamic PHP scripts which produce content generated by WordPress.

**Advanced Tip:** if you have this set to `No`, but you DO want to allow a few special URLs to be cached by the browser; you can add this parameter to your URL `?qcABC=1`. This tells Quick Cache that it's OK for the browser to cache that particular URL. In other words, the `qcABC=1` parameter tells Quick Cache NOT to send no-cache headers to the browser.

![client-site-cache](https://f.cloud.github.com/assets/53005/2092097/9e63c1a8-8ea7-11e3-8860-9844e4181239.png)

Logged-In Users
---------------

*This option is only available in [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/).*

### Caching Enabled for Logged-In Users & Comment Authors?

This should almost ALWAYS be set to `No`. Most sites will NOT want to cache content generated while a user is logged-in. Doing so could result in a cache of dynamic content generated specifically for a particular user, where the content being cached may contain details that pertain only to the user that was logged-in when the cache was generated. Imagine visiting a website that says you're logged-in as Billy Bob (but you're not Billy Bob; NOT good). In short, do NOT turn this on unless you know what you're doing.

**Exception (Membership Sites):** If you run a site with many users and the majority of your traffic comes from users who ARE logged-in, please choose: `Yes (maintain separate cache)`. Quick Cache will operate normally; but when a user is logged-in, the cache is user-specific. Quick Cache will intelligently refresh the cache when/if a user submits a form on your site with the GET or POST method. Or, if you make changes to their account (or another plugin makes changes to their account); including user option|meta additions, updates & deletions too. However, please note that enabling this feature (e.g. user-specific cache entries); will eat up MUCH more disk space. That being said, the benefits of this feature for most sites will outweigh the disk overhead (e.g. it's NOT an issue in most cases). Unless you are short on disk space (or you have MANY thousands of users), the disk overhead is neglible.

**Configuration Options:**

- No, do NOT cache; or serve a cache file when a user is logged-in (safest option).
- Yes, and maintain a separate cache for each user (recommended for membership sites).
- Yes, but DON'T maintain a separate cache for each user (I know what I'm doing).

**Note:** For most sites, the majority of their traffic (if not all of their traffic) comes from visitors who are not logged in, so disabling the cache for logged-in users is NOT ordinarily a performance issue. When a user IS logged-in, disabling the cache is considered ideal, because a logged-in user has a session open with your site; and the content they view should remain very dynamic in this scenario.

**Note:** This setting includes some users who AREN'T actually logged into the system, but who HAVE authored comments recently. Quick Cache includes comment authors as part of it's logged-in user check. This way comment authors will be able to see updates to the comment thread immediately; and, so that any dynamically-generated messages displayed by your theme will work as intended. In short, Quick Cache thinks of a comment author as a logged-in user, even though technically they are not. ~ Users who gain access to password-protected Posts/Pages are also included.

![logged-in-users](https://f.cloud.github.com/assets/53005/2092101/9e67f7c8-8ea7-11e3-9a91-206878e02616.png)

GET Requests
------------

### Caching Enabled for GET (Query String) Requests?

This should almost ALWAYS be set to `No`. UNLESS, you're using unfriendly Permalinks. In other words, if all of your URLs contain a query string (e.g. `/?key=value`); you're using unfriendly Permalinks. Ideally, you would refrain from doing this; and instead, update your Permalink options immediately; which also optimizes your site for search engines. That being said, if you really want to use unfriendly Permalinks, and ONLY if you're using unfriendly Permalinks, you should set this to `Yes`; and don't worry too much, the sky won't fall on your head :-)

**Configuration Options:**

- No, do NOT cache (or serve a cache file) when a query string is present.
- Yes, I would like to cache URLs that contain a query string.

**Note:** POST requests (i.e. forms with `method="post"`) are always excluded from the cache, which is the way it should be. Any POST/PUT/DELETE request should NEVER (ever) be cached. CLI (and self-serve) requests are also excluded from the cache (always). A CLI request is one that comes from the command line; commonly used by CRON jobs and other automated routines. A self-serve request is an HTTP connection established from your site -â&#128;º to your site. For instance, a WP Cron job, or any other HTTP request that is spawned not by a user, but by the server itself.

**Advanced Tip:** If you are NOT caching GET requests (recommended), but you DO want to allow some special URLs that include query string parameters to be cached; you can add this special parameter to any URL `?qcAC=1`. This tells Quick Cache that it's OK to cache that particular URL, even though it contains query string arguments.

![get-requests](https://f.cloud.github.com/assets/53005/2092100/9e6672d6-8ea7-11e3-854f-89ca6aac46ad.png)

RSS, RDF, and Atom Feeds
------------------------

### Caching Enabled for RSS, RDF, Atom Feeds?

This should almost ALWAYS be set to `No`. UNLESS, you're sure that you want to cache your feeds. If you use a web feed management provider like GoogleÂ® Feedburner and you set this option to `Yes`, you may experience delays in the detection of new posts.

**Configuration Options:**

- No, do NOT cache (or serve a cache file) when displaying a feed.
- Yes, I would like to cache feed URLs.

**Note:** This option affects all feeds served by WordPress, including the site feed, the site comment feed, post-specific comment feeds, author feeds, search feeds, and category and tag feeds. See also: WordPress Feeds.

![rss-rdf-and-atom-feeds](https://f.cloud.github.com/assets/53005/2092102/9e6f3768-8ea7-11e3-83da-5c2954f96860.png)

URI Exclusion Patterns
----------------------

*This option is only available in [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/).*

### Don't Cache These Special URI Exclusion Patterns?

Sometimes there are certain cases where a particular file, or a particular group of files, should never be cached. This is where you will enter those if you need to (one per line). Searches are performed against the `REQUEST_URI`; i.e. `/path/?query` (case sensitive). So, don't put in full URLs here, just word fragments found in the file path (or query string) is all you need, excluding the http:// and domain name. A wildcard `*` character can also be used when necessary; e.g. `/category/abc-followed-by-*`; (where `*` = anything, 0 or more characters in length).

```

```

**Tip:** let's use this example URL: `http://www.example.com/post/example-post-123`. To exclude this URL, you would put this line into the field above: `/post/example-post-123`. Or, you could also just put in a small fragment, like: `example` or `example-*-123` and that would exclude any URI containing that word fragment.

**Note:** please remember that your entries here should be formatted as a line-delimited list; e.g. one exclusion pattern per line.

![uri-exclusion-patterns](https://f.cloud.github.com/assets/53005/2092103/9e700198-8ea7-11e3-9ee9-903f837dcf20.png)

HTTP Referrer Exclusion Patterns
--------------------------------

*This option is only available in [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/).*

### Don't Cache These Special HTTP Referrer Exclusion Patterns?

Sometimes there are special cases where a particular referring URL (or referring domain) that sends you traffic; or even a particular group of referring URLs or domains that send you traffic; should result in a page being loaded on your site that is NOT from the cache (and that resulting page should never be cached). This is where you will enter those if you need to (one per line). Searches are performed against the `HTTP_REFERER` (case sensitive). A wildcard `*` character can also be used when necessary; e.g. `*.domain.com`; (where `*` = anything, 0 or more characters in length).

**Tip:** let's use this example URL: `http://www.referring-domain.com/search/?q=search+terms`. To exclude this referring URL, you could put this line into the field above: `www.referring-domain.com`. Or, you could also just put in a small fragment, like: `/search/` or `q=*`; and that would exclude any referrer containing that word fragment.

**Note:** please remember that your entries here should be formatted as a line-delimited list; e.g. one exclusion pattern per line.

![http-referrer-exclusion-patterns](https://f.cloud.github.com/assets/53005/2092105/9e7046a8-8ea7-11e3-99b3-29e07406ea20.png)

User-Agent Exclusion Patterns
-----------------------------

*This option is only available in [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/).*

### Don't Cache These Special User-Agent Exclusion Patterns?

Sometimes there are special cases when a particular user-agent (e.g. a specific browser or a specific type of device); should be shown a page on your site that is NOT from the cache (and that resulting page should never be cached). This is where you will enter those if you need to (one per line). Searches are performed against the `HTTP_USER_AGENT` (case insensitive). A wildcard `*` character can also be used when necessary; e.g. `Android *; Chrome/* Mobile`; (where `*` = anything, 0 or more characters in length).

```
w3c_validator
```

**Tip:** if you wanted to exclude iPhones put this line into the field above: `iPhone;*AppleWebKit`. Or, you could also just put in a small fragment, like: `iphone`; and that would exclude any user-agent containing that word fragment. Note, this is just an example. With a default installation of Quick Cache, there is no compelling reason to exclude iOS devices (or any mobile device for that matter).

**Note:** please remember that your entries here should be formatted as a line-delimited list; e.g. one exclusion pattern per line.

![user-agent-exclusion-patterns](https://f.cloud.github.com/assets/53005/2092109/9e7a0e90-8ea7-11e3-8d7a-2ed7fbc9399d.png)

GZIP Compression
----------------

### GZIP Compression (Optional; Highly Recommended)

You don't have to use an `.htaccess` file to enjoy the performance enhancements provided by this plugin; caching is handled automatically by WordPress/PHP alone. That being said, if you want to take advantage of the additional speed enhancements associated w/ GZIP compression (and we do recommend this), then you WILL need an `.htaccess` file to accomplish that part.

Quick Cache fully supports GZIP compression on its output. However, it does not handle GZIP compression directly. We purposely left GZIP compression out of this plugin, because GZIP compression is something that should really be enabled at the Apache level or inside your `php.ini` file. GZIP compression can be used for things like JavaScript and CSS files as well, so why bother turning it on for only WordPress-generated pages when you can enable GZIP at the server level and cover all the bases!

If you want to enable GZIP, create an `.htaccess` file in your WordPressÂ® installation directory, and put the following few lines in it. Alternatively, if you already have an `.htaccess` file, just add these lines to it, and that is all there is to it. GZIP is now enabled in the recommended way! See also: video about GZIP Compression.

    <IfModule mod_deflate.c>
    	<IfModule mod_filter.c>
    		AddOutputFilterByType DEFLATE text/plain text/html application/x-httpd-php-source
    		AddOutputFilterByType DEFLATE text/xml application/xml application/xhtml+xml application/xml-dtd
    		AddOutputFilterByType DEFLATE application/rdf+xml application/rss+xml application/atom+xml image/svg+xml
    		AddOutputFilterByType DEFLATE text/css text/javascript application/javascript application/x-javascript
    		AddOutputFilterByType DEFLATE font/truetype application/x-font-ttf font/opentype application/x-font-otf
    	</IfModule>
    </IfModule>
**Or**, if your server is missing `mod_deflate`/`mod_filter`; open your **php.ini** file and add this line: `zlib.output_compression = on`

![gzip-compression](https://f.cloud.github.com/assets/53005/2092104/9e700fda-8ea7-11e3-8e6a-5d171d0b1944.png)

MD5 Version Salt
----------------

*This option is only available in [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/).*

###  GEEK ALERT This is for VERY advanced users only...

Quick Cache stores its cache files using an md5() hash of the PROTOCOL://HOST/URI that it's caching. If you want to build these hash strings out of something more than this, you can add a Salt to the mix. So, instead of just `md5($_SERVER['HTTPS'].$_SERVER['HTTP_HOST'].$_SERVER['REQUEST_URI'])`, you might prefer something like `md5((string)@$_COOKIE['my_cookie'].$_SERVER['HTTPS'].$_SERVER['HTTP_HOST'].$_SERVER['REQUEST_URI'])`; where the Version Salt is `(string)@$_COOKIE['my_cookie']`.

This would create multiple cached versions of each page; based on the value of `$_COOKIE['my_cookie']`. If `$_COOKIE['my_cookie']` is empty, then just `$_SERVER['HTTPS'].$_SERVER['HTTP_HOST'].$_SERVER['REQUEST_URI']` are used. In this way, a Version Salt gives you the ability to dynamically create multiple variations of the cache, and those dynamic variations will be served on subsequent visits; e.g. if a visitor has this cookie (of a certain value) they will see pages which were cached with this version (i.e. w/ this Version Salt).

A Version Salt can be a single variable like `$_COOKIE['my_cookie']`, or it can be a combination of multiple variables, like `$_COOKIE['my_cookie'].$_COOKIE['my_other_cookie']`. When using multiple variables, please separate them with a dot, as shown in the example. Experts could even use PHP ternary expressions that evaluate into something. For example: `((preg_match('/iPhone/i', $_SERVER['HTTP_USER_AGENT'])) ? 'iPhones' : '')`. This would force a separate version of the cache to be created for iPhones.

### Create An MD5 Version Salt For Quick Cache? 150% OPTIONAL

```
md5("VERSION_SALT_GOES_HERE".$_SERVER['HTTPS'].$_SERVER['HTTP_HOST'].$_SERVER['REQUEST_URI'])
```

Super Globals work here; `$GLOBALS['table_prefix']` is a popular one. Or, perhaps a PHP Constant defined in `/wp-config.php`; such as `WPLANG` or `DB_HOST`.

**Important:** your Version Salt is scanned for PHP syntax errors via `phpCodeChecker.com`. If errors are found, you'll receive a notice in the Dashboard.

![md5-version-salt](https://f.cloud.github.com/assets/53005/2092107/9e71d39c-8ea7-11e3-9ec0-12ca72c96d46.png)

Theme/Plugin Developers
-----------------------

### Developing a Theme or Plugin for WordPress?

**Tip:** Quick Cache can be disabled temporarily. If you're a theme/plugin developer, you can set a flag within your PHP code to disable the cache engine at runtime. Perhaps on a specific page, or in a specific scenario. In your PHP script, set: `$_SERVER['QUICK_CACHE_ALLOWED'] = FALSE;` or `define('QUICK_CACHE_ALLOWED', FALSE)`. Quick Cache is also compatible with: `define('DONOTCACHEPAGE', TRUE)`. It does't matter where or when you define one of these, because Quick Cache is the last thing to run before script execution ends.

### Writing "Advanced Cache" Plugins Specifically for Quick Cache

Theme/plugin developers can take advantage of the Quick Cache plugin architecture by creating PHP files inside this special directory: `/wp-content/ac-plugins/`. There is an [example plugin file @ GitHub](https://github.com/WebSharks/Quick-Cache/blob/000000-dev/quick-cache/includes/ac-plugin.example.php) (please review it carefully and ask questions). If you develop a plugin for Quick Cache, please share it with the community by publishing it in the plugins respository at WordPress.org.

**Why does Quick Cache have it's own plugin architecture?** WordPress loads the `advanced-cache.php` drop-in file (for caching purposes) very early-on; before any other plugins or a theme. For this reason, Quick Cache implements it's own watered-down version of functions like `add_action()`, `do_action()`, `add_filter()`, `apply_filters()`.

![theme-plugin-developers](https://f.cloud.github.com/assets/53005/2092108/9e792e1c-8ea7-11e3-971d-283ba24dd41f.png)

Import/Export Options
---------------------

*This option is only available in [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/).*

### Import Options from Another Quick Cache Installation?

Upload your `quick_cache-options.json` file and click "Save All Changes" below. The options provided by your import file will override any that exist currently.

### Export Existing Options from this Quick Cache Installation?

Download your existing options and import them all into another Quick Cache installation; saves time on future installs.

![import-export-options](https://f.cloud.github.com/assets/53005/2092106/9e710f52-8ea7-11e3-8702-3819313cf86c.png)