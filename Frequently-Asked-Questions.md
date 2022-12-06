## Table of Contents

1. [How can I specify a redirect URL on login?](https://github.com/kevinvess/wp-force-login/wiki/Frequently-Asked-Questions/_edit#1-how-can-i-specify-a-redirect-url-on-login)
2. [How can I add exceptions for certain pages or posts?](https://github.com/kevinvess/wp-force-login/wiki/Frequently-Asked-Questions/_edit#2-how-can-i-add-exceptions-for-certain-pages-or-posts)
3. [How do I hide the "← Back to {sitename}" link on the login screen?](https://github.com/kevinvess/wp-force-login/wiki/Frequently-Asked-Questions/_edit#3-how-do-i-hide-the--back-to-sitename-link-on-the-login-screen)

&nbsp;

## 1. How can I specify a redirect URL on login?

By default, the plugin sends visitors back to the URL they tried to access. However, you can redirect users to a specific URL by adding the built-in WordPress filter [login_redirect](https://developer.wordpress.org/reference/hooks/login_redirect/) to your functions.php file.


## 2. How can I add exceptions for certain pages or posts?
You can bypass Force Login based on any condition or specify an array of URLs to allow by adding the following filter to your functions.php file.

You may use the WordPress [Conditional Tags](https://developer.wordpress.org/themes/references/list-of-conditional-tags/) in your code.

```php
/**
 * Bypass Force Login to allow for exceptions.
 *
 * @param bool $bypass Whether to disable Force Login. Default false.
 * @param string $visited_url The visited URL.
 * @return bool
 */
function my_forcelogin_bypass( $bypass, $visited_url ) {

  // Example 1: Allow these pages
  if ( is_page( array( 'my-page', 'Another Page', 1234 ) ) ) {
    $bypass = true;
  }

  // Example 2: Allow these absolute URLs
  $allowed = array(
    home_url( '/my-page/' ),
    home_url( '/2015/03/post-title/' ),
  );
  if ( ! $bypass ) {
    $bypass = in_array( $visited_url, $allowed );
  }

  return $bypass;
}
add_filter( 'v_forcelogin_bypass', 'my_forcelogin_bypass', 10, 2 );
```

Check out the [Bypass Dynamic URLs](https://github.com/kevinvess/wp-force-login/wiki/Bypass-Dynamic-URLs) page for additional examples for allowing dynamic URLs.


## 3. How do I hide the "← Back to {sitename}" link on the login screen?

The WordPress login screen includes a "← Back to {sitename}" link below the login form; which may not actually take you back to the site while Force Login is activated. You can hide this link by adding the following action to your functions.php file.

**Requires:** WordPress 2.5 or higher

```php
// Hide the 'Back to {sitename}' link on the login screen.
function my_forcelogin_hide_backtoblog() {
  echo '<style type="text/css">#backtoblog{display:none;}</style>';
}
add_action('login_enqueue_scripts', 'my_forcelogin_hide_backtoblog');
```