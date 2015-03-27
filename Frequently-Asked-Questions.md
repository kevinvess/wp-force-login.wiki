**How can I specify a URL to redirect to on login?**

By default, the plugin sends visitors back to the URL they tried to visit. However, you can set a specific URL to always redirect users to by adding the following filter to your functions.php file.

The URL must be absolute (as in, http://example.com/mypage/). Recommended: `site_url( '/mypage/' )`.

```php
/**
 * Set the URL to redirect to on login using $_SERVER['PATH_INFO'].
 *
 * @return string URL to redirect to on login. Must be absolute.
 **/
function my_forcelogin_redirect() {
  $url  = isset( $_SERVER['HTTPS'] ) && 'on' === $_SERVER['HTTPS'] ? 'https' : 'http';
  $url .= '://' . $_SERVER['SERVER_NAME'];
  $url .= in_array( $_SERVER['SERVER_PORT'], array('80', '443') ) ? '' : ':' . $_SERVER['SERVER_PORT'];
  $url .= $_SERVER['PATH_INFO'];

  if( empty($_SERVER['PATH_INFO']) )
    return site_url();
  else
    return $url;
}
add_filter('v_forcelogin_redirect', 'my_forcelogin_redirect', 10, 1);
```

**How can I add exceptions for certain pages or posts?**

You can specify an array of URLs to whitelist by adding the following filter to your functions.php file. Each URL must be absolute (as in, http://example.com/mypage/). Recommended: `site_url( '/mypage/' )`.

```php
/**
 * Filter Force Login to allow exceptions for specific URLs.
 *
 * @return array An array of URLs. Must be absolute.
 **/
function my_forcelogin_whitelist() {
  return array(
    site_url( '/mypage/' ),
    site_url( '/2015/03/post-title/' )
  );
}
add_filter('v_forcelogin_whitelist', 'my_forcelogin_whitelist', 10, 1);
```