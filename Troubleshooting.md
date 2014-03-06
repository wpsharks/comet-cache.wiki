### Table of Contents

- [List of Incompatible Plugins](#list-of-incompatible-plugins)
- [Nginx](#wiki-nginx)
- [Mobile Themes](#wiki-mobile-themes)

---

## List of Incompatible Plugins

If you're having issues running Quick Cache, a great first step is to verify that you're not running any of these plugins, which have been known to cause problems:

- **Force Gzip** - Force Gzip uses `ob_gzhandler()`, which Quick Cache is not compatible with. Quick Cache is not compatible with output buffers that attempt to pre-compress HTML output.
- **CSS-JS-Booster** - CSS-JS-Booster uses `ob_gzhandler()`, which Quick Cache is not compatible with. Quick Cache is not compatible with output buffers that attempt to pre-compress HTML output.

## Nginx

Quick Cache and Quick Cache Pro both support the Nginx web server. If you're having issues, here are a few things to try:

- If you have Zlib compression enabled, try disabling it.

## Mobile Themes

If you're having issues with your Mobile Theme appearing on the Desktop, or the Desktop Theme appearing on mobile devices, Quick Cache is probably caching your mobile theme and then showing it to all visitors, including your Desktop visitors. To prevent this from happening, you'll need to tell Quick Cache to disable caching for mobile devices.

With [Quick Cache Pro](http://websharks-inc.com/product/quick-cache/), you can specify a list of User-Agent Exclusion Patterns in **Dashboard → Quick Cache → User-Agent Exclusion Patterns**:

    iPhone * Mobile
    iPod * Mobile
    Android * Mobile
    BB * Mobile Safari
    BlackBerry * Mobile Safari
    IEMobile/10.0 * Touch
    IEMobile/7.0
    IEMobile/9.0
    webOS

For more information about this feature, see the [Plugin Options Documentation](https://github.com/WebSharks/Quick-Cache/wiki/Plugin-Options#wiki-user-agent-exclusion-patterns).