# Building an administration panel
The administration panel is the main port of user interaction for a GetSimple administrator. It should:

* Look as much like the core administration panel as possible
* Allow the administrator to change aspects of the plugin that you allow them to
* Inform the administrator of the status of any changes they make (e.g. tell them if they were successful, or if there were any errors)
* (If necessary) divide up blocks of logic into pages that can easily be navigated

The SDK allows you to achieve the above with relative ease. Assuming that you have your `Plugin` class, your task is to implement the `adminPanel` method. It is launched when the administration panel is rendered once the admin visits `/admin/load.php?id=sdk`.

```php
class Plugin extends GSPDKPlugin {
  // ...

  // Renders the administration panel
  // @return (void)
  protected static function adminPanel() {
    // Implementation here!
  }

  // ...
}
```

The first thing you'll want to do is run any initialization processes. This means building the necessary data structures for your plugin to be useful. To that end, we will use the `GSPDKUtils` singleton methods to create the appropriate folders and xml files.

```php
protected static function adminPanel() {
  // Wrapping everything in a try block in case an error is thrown
  try {
    // Create directory /data/other/sdk/ if it doesn't exist
    // This also creates an .htaccess file for us that protects the folder
    // from being accessed by front-end users
    GSPDKUtils::mkDir('sdk/');

    // Now create a settings file with some default data
    // These are completely arbitrary settings: make them whatever you need
    GSPDKUtils::mkFile('sdk/settings', array(
      'height' => '200px',
      'width'  => '600px',
      // ...
    ));

    // ...
  } catch (Exception $error) {
    // Error handling if there was a problem creating the data structure
    // ...
  }
}
```

It would probably be wise to wrap this initialization into a private method so that it is absolutely clear what is happening:

```php
// Plugin initialization
private static function initializeSettings() {
  GSPDKUtils::mkDir('sdk/');

  GSPDKUtils::mkFile('sdk/settings', array(
    'height' => '200px',
    'width'  => '600px',
  ));
}

// Rendering the administration panel
protected static function adminPanel() {
  try {
    self::initializeSettings();

    // ...
  } catch (Exception $error) {
    // ...
  }
}
```

Now, assuming that the initialization was successful, we want to render the administration panel. In this panel, we will have 3 pages:

* A landing page which has general information about the plugin's use
* A settings page in which the admin can configure the plugin
* An error page that is shown when there is a catastrophic error (like the initialization failing)

To achieve this, we will define these pages in separate files in the `/sdk/admin/` folder: `main.php`, `settings.php` and `error.php`, and map the following urls to those `include` those files:

```
admin/load.php?id=sdk            --> main.php
admin/load.php?id=sdk&p=settings --> settings.php
admin/load.php?id=sdk&p=error    --> error.php
```

This will be done using the `adminRoute` method from `GSPDKUtils`.

```php
protected static function adminPanel() {
  try {
    self::initializeSettings();

    // Map each of the urls
    GSPDKUtils::adminRoute('',         'admin/main.php');
    GSPDKUtils::adminRoute('settings', 'admin/settings.php');
    GSPDKUtils::adminRoute('error',    'admin/error.php');
  } catch (Exception $error) {
    // ...
  }
}
```

The rendering of the correct page will be done after `adminPanel` finishes executing. Because of this, we can render a quick navigation menu at the top of the page:

```php
protected static function adminPanel() {
  try {
    self::initializeSettings();

    GSPDKUtils::adminRoute('',         'admin/main.php');
    GSPDKUtils::adminRoute('settings', 'admin/settings.php');
    GSPDKUtils::adminRoute('error',    'admin/error.php');

    // Quicknav links
    $links = array(
      // Main
      array(
        'label' => self::i18n('MAIN'),
        'link' => self::getAdminUrl(''),
      ),
      // Settings
      array(
        'label' => self::i18n('SETTINGS'),
        'link' => self::getAdminUrl('settings'),
      )
    );

    // Rendering
    $quicknav = GSPDKUI::quicknav($links);
    echo $quicknav;
  } catch (Exception $error) {
    // ...
  }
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