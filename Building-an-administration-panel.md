# Building an administration panel
[Introduction]
[Need to rename classes]


```php
class SimplePlugin extends GSUtilsPlugin {
  // ...

  // Renders the administration panel
  // @return (void)
  protected static function adminPanel() {
    try {
      // Initialization
      // Create a directory in /data/other/ to house your data
      GSUtils::mkDir('simple_plugin/');

      // Create an initial settings file for your plugin
      GSUtils::mkFile('simple_plugin/settings', array(
        'setting1' => 'First setting',
        'setting2' => 'Second setting',
        // ...
      ));

      // Route your back-end pages
      // Main page (admin url is /admin/load.php?id=simple_plugin)
      self::route('', 'admin/main.php');

      // Settings (admin url is /admin/load.php?id=simple_plugin&settings)
      self::route('settings', 'admin/settings.php');
    } catch (Exception $error) {
      // Error if initialization failed
      // The @false param makes it route the current url
      self::route(false, 'admin/error.php');
    }
  }

  // ...
}
```

Now create/edit your routing pages. These files dictate what will be shown on a page with the url given by the `route` method.

##### Main page
```html+php
<?php
  // /plugins/simple_plugin/admin/main.php
  // We are using the GSUtilsUI object to render our text with the desired
  // markup for the admin panel's interface
  $title   = GSUtilsUI::title(self::i18n('PLUGIN_TITLE'));
  $content = GSUtilsUI::paragraph(self::i18n('MAIN_MSG'));
?>

<!--title-->
<?php echo $title; ?>

<!--content-->
<?php echo $content; ?>
```

##### Settings page
```html+php
<?php
  // /plugins/simple_plugin/admin/settings.php
  $title   = GSUtilsUI::title(self::i18n('SETTINGS'));
  $content = /* UI for your settings page */;
?>

<!--title-->
<?php echo $title; ?>

<!--settings-->
<?php echo $content; ?>

<!--note that this settings page does not do anything in this example-->
<!--the file in the repository provides a working implementation-->
```

##### Initialization error page
```html+php
<?php
  // /plugins/simple_plugin/admin/error.php
  $title    = GSUtilsUI::title(self::i18n('ERROR'));
  $errorMsg = GSUtilsUI::error(self::i18n('INIT_ERROR_MSG'));
?>

<!--title-->
<?php echo $title; ?>

<!--error message-->
<?php echo $errorMsg; ?>
```