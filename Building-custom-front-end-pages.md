So you're designing a plugin that has an effect on the front-end. In particular, you want to have your own set of pages for the front end. How do you achieve this with the SDK?

In this tutorial, we will show how to produce 3 custom front-end pages for an example plugin.

Edit your `Example` class and implement the `frontPages` method:

```php
class Example extends GSPlugin {
  // ...

  protected static function frontPages() {
    // Your implementation will go here
  }

  // ...
}
```

We will assume that some data for the plugin already exists, and it is merely a case of displaying the data on the desired pages. Lets say that we have some data in files `/data/other/example/page1`, `/data/other/example/page2`, and `/data/other/example/page3` (where each file has a `title` and `contents` attribute) and we want to display them on `https://yoursite.com/example/pageX` (for `X` in `[1,2,3]`).

The files `/plugins/example/pages/pageX.php` which will dictate how the pages will be displayed. We will route to these files in a very similar way that we did to routing pages on the admin panel:

```php
class Example extends GSPlugin {
  // ...

  protected static function frontPages() {
    self::frontRoute('example/page1', 'pages/page1.php');
    self::frontRoute('example/page2', 'pages/page2.php');
    self::frontRoute('example/page3', 'pages/page3.php');
  }

  // ...
}
```

Now on each `pageX.php` file, we get the appropriate data and display it.

### `page1.php`
```html+php
<?php

// Wrap in a try block in case an error is thrown
try {
  // Get the page data
  $page1 = GSPluginUtils::getFile('example/page1');

  // Set the page title
  self::setPageTitle($page1['title']);

  // Print out the contents
  echo $page1['contents'];
} catch (Exception $error) {
  // Error handling
  self::setPageTitle('404');
  echo self::i18n('PAGE_NOT_FOUND');
}
```

The other pages are done in identical fashion.