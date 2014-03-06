You can call any class method that is declared as a public function in `quick-cache.inc.php` or `quick-cache-pro.inc.php` using `$GLOBALS['quick_cache']->any_public_method()`.

For example, if you wanted to clear the cache every time a post was saved or updated (i.e., when the `save_post` action is fired), you could add the following to your theme's `functions.php` file:

```php
add_action( 'save_post', 'my_custom_clear_cache', 10, 1 );

function my_custom_clear_cache( ) {
    $GLOBALS['quick_cache']->clear_cache();
}
```