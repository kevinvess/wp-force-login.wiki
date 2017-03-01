Below are examples of the different methods for whitelisting dynamic URLs:

### Method 1 - Page URL Regardless of Query String

```php
/**
 * Filter Force Login to allow exceptions for specific URLs.
 *
 * @return array An array of URLs. Must be absolute.
 */
function my_forcelogin_whitelist( $whitelist ) {
  // Get visited URL without query string
  $url_path = preg_replace('/\?.*/', '', $_SERVER['REQUEST_URI']);

  // Whitelist URLs
  if ( '/page-name/' === $url_path ) {
    $whitelist[] = site_url($_SERVER['REQUEST_URI']);
  }
  if ( '/page-name.php' === $url_path ) {
    $whitelist[] = site_url($_SERVER['REQUEST_URI']);
  }
  return $whitelist;
}
add_filter('v_forcelogin_whitelist', 'my_forcelogin_whitelist', 10, 1);
```

### Method 2 - Page URL with Query String

```php
/**
 * Filter Force Login to allow exceptions for specific URLs.
 *
 * @return array An array of URLs. Must be absolute.
 */
function my_forcelogin_whitelist( $whitelist ) {
  $whitelist[] = site_url( '/page-name/?' . $_SERVER['QUERY_STRING'] );
  $whitelist[] = site_url( '/page-name.php?' . $_SERVER['QUERY_STRING'] );
  return $whitelist;
}
add_filter('v_forcelogin_whitelist', 'my_forcelogin_whitelist', 10, 1);
```

### Method 3 - Page URL based on Query String Parameter(s) and/or Value(s)

```php
/**
 * Filter Force Login to allow exceptions for specific URLs.
 *
 * @return array An array of URLs. Must be absolute.
 */
function my_forcelogin_whitelist( $whitelist ) {
  // whitelist URL if query string contains 'parameter'
  if ( isset($_GET['parameter']) ) {
    $whitelist[] = site_url($_SERVER['REQUEST_URI']);
  }
  // whitelist URL where 'value' is equal to query string 'parameter'
  if ( $_GET['parameter'] == 'value' ) {
    $whitelist[] = site_url($_SERVER['REQUEST_URI']);
  }
  return $whitelist;
}
add_filter('v_forcelogin_whitelist', 'my_forcelogin_whitelist', 10, 1);
```

### Method 4 - Page URL within a Specified Directory

```php
/**
 * Filter Force Login to allow exceptions for specific URLs.
 *
 * @return array An array of URLs. Must be absolute.
 */
function my_forcelogin_whitelist( $whitelist ) {
  // Get visited URL without query string
  $url_path = preg_replace('/\?.*/', '', $_SERVER['REQUEST_URI']);

  // whitelist any page URL within the specified directory
  if ( in_array('page-directory', explode('/', $url_path)) ) {
    $whitelist[] = site_url($_SERVER['REQUEST_URI']);
  }
  if ( in_array('wp-admin', explode('/', $url_path)) ) {
    $whitelist[] = site_url($_SERVER['REQUEST_URI']);
  }
  return $whitelist;
}
add_filter('v_forcelogin_whitelist', 'my_forcelogin_whitelist', 10, 1);
```