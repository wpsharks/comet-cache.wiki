# Clear and Wipe Cache Routines

Quick Cache occasionally needs to automatically clear or wipe the cache when certain events on your site occur that may cause the cache files to become outdated. 

For example, if you change your WordPress theme, all of the cache files that were generated when the previous theme was active would contain HTML from the previous theme and would therefore would no longer be current. 

If Quick Cache does not automatically clear all of the cache files from the cache directory after you switch your theme, visitors to your site will be served cache files that reflect the previous theme, not the current theme.

## What are Clear Cache Routines?

Clear Cache routines automatically clear all cache files for the current blog. By default, this means everything inside the following directories (assuming the current blog is `http://example.com`):

- `wp-content/cache/quick-cache/cache/http/example-com/`
- `wp-content/cache/quick-cache/htmlc/private/http/example-com/`
- `wp-content/cache/quick-cache/htmlc/public/http/example-com/`

### Events that automatically trigger a clear cache routine

- Quick Cache plugin activation 
- Changes to General, Reading, Discussion, or Permalink settings (in **Dashboard → Settings**)
- Changes to the current theme selection (**Dashboard → Appearance → Themes**)
- Change Navigation Menus (**Dashboard → Appearance → Menus**)
- Change Terms (e.g., add/edit/delete Categories, Tags, etc.)
- Change Links (e.g., add/edit/delete Links, if used)
- Upgrade an active WordPress component (e.g., plugins, themes, or WordPress Core updates)

## What are Wipe Cache Routines?

Wipe Cache routines automatically wipe out all cache files in the cache directory. By default, this means everything inside the following directories:

- `wp-content/cache/quick-cache/cache/` (except for `.htaccess`, `qc-advanced-cache`, and `qc-auto-cache.log`)
- `wp-content/cache/quick-cache/htmlc/private/` (except for `.htaccess`)
- `wp-content/cache/quick-cache/htmlc/public/`

### Events that automatically trigger a wipe cache routine

- When deleting the Quick Cache plugin
- When upgrading to a new version of Quick Cache
- When saving (i.e., changing) the Quick Cache Options (**Dashboard → Quick Cache → Plugin Options**)
- When restoring the default Quick Cache Options via the 'Restore' button (**Dashboard → Quick Cache → Plugin Options**)

# How to Disable Automatic Clear / Wipe Routines

_Note: This is a [Quick Cache Pro](http://www.websharks-inc.com/product/quick-cache/) feature._

If you're running a very large site with _many_ cache files, you may want manual control over when the cache is cleared or wiped. 

You can disable the Clear and Wipe cache routines using an [MU-Plugin](http://codex.wordpress.org/Must_Use_Plugins). 

An MU-Plugin is always active and does not require activation. As soon as a plugin file is created in the `mu-plugins` directory, the MU-Plugin is immediately active and the only way to disable it is to delete the plugin file from the `mu-plugins` directory.

Please create the `wp-content/mu-plugins/` directory if it does not already exist and then add one of the following PHP files to that directory. 

**Note:** These MU-Plugins only disable the automatic routines; the manual Clear Cache button, and the Wipe Cache button in MultiSite environments, still function from the WordPress Dashboard as expected. Also, auto-purge routines still function as expected; i.e., cache files for a Page/Post are still purged when the Page/Post is updated, along with any associated cache files (e.g., Home Page cache file, Posts Page cache file, Category/Tag/Author archive view cache files, etc.).

**WARNING: Disabling these automatic routines is not recommended. The following MU-Plugins should only be used by advanced site owners who understand the implications of disabling these automatic routines and who are able to take manual intervention when the cache should be cleared or wiped.** 

## Disable Clear Cache Routines

Inside `wp-content/mu-plugins/` create this file: `qc-disable-auto-clear-cache-routines.php`:

```php
<?php
/*
Plugin Name: Disable Quick Cache Clear Routines
Description: Disables all automatic Quick Cache Clear Routines
Author: Raam Dev
Version: 1.0
Author URI: http://www.websharks-inc.com
*/

add_filter('quick_cache_disable_auto_clear_cache_routines', '__quick_cache_disable_auto_clear_cache_routines', 10, 0);

function __quick_cache_disable_auto_clear_cache_routines() {
	return TRUE; // Yes, disable Quick Cache Clear Routines
}

```

## Disable Wipe Cache Routines

Inside `wp-content/mu-plugins/` create this file: `qc-disable-auto-wipe-cache-routines.php`:

```php
<?php
/*
Plugin Name: Disable Quick Cache Wipe Cache Routines
Description: Disables all automatic Quick Cache Wipe Cache Routines
Author: Raam Dev
Version: 1.0
Author URI: http://www.websharks-inc.com
*/

add_filter('quick_cache_disable_auto_wipe_cache_routines', '__quick_cache_disable_auto_wipe_cache_routines', 10, 0);

function __quick_cache_disable_auto_wipe_cache_routines() {
	return TRUE; // Yes, disable Quick Cache Wipe Cache Routines
}
```

## Disable both Clear and Wipe Cache Routines

Inside `wp-content/mu-plugins/` create this file: `qc-disable-auto-clear-wipe-cache-routines.php`:

```php
<?php
/*
Plugin Name: Disable Quick Cache Clear and Wipe Cache Routines
Description: Disables all automatic Quick Cache Clear and Wipe Cache Routines
Author: Raam Dev
Version: 1.0
Author URI: http://www.websharks-inc.com
*/

add_filter('quick_cache_disable_auto_wipe_cache_routines', '__quick_cache_disable_auto_clear_wipe_cache_routines', 10, 0);
add_filter('quick_cache_disable_auto_clear_cache_routines', '__quick_cache_disable_auto_clear_wipe_cache_routines', 10, 0);

function __quick_cache_disable_auto_clear_wipe_cache_routines() {
	return TRUE; // Yes, disable Quick Cache Clear and Wipe Cache Routines
}
```