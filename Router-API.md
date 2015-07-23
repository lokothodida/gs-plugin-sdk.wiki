# Router API
```php
$router = new GSRouter($params);
// or
$router = gs_router($params);
```

## add
Adds a route
```php
/* 
 * @param (string|false) $route   a string or regular expression
 * @param (string)       $action  an action to perform if the $route matches the current url
 */
// Route 'blog' page to your_plugin/index/index.php
$router->add('blog', 'index/index.php');

// Route 'blog/archive' page to your_plugin/index/archive.php
$router->add('blog/archive', 'index/archive.php');
```

## run
Checks which route matches the best
```php
/*
 * @return (array)  $success  the action and parameter matches from the regex; empty array otherwise
 */
$run = $routes->run();

if (count($run)) {
  include($run['action']);
}
```