# Installation
## Table of Contents
* [Starting a plugin from scratch](#starting-a-plugin-from-scratch)
  * [Plugin registration](#plugin-registration)
  * [Administration panel](#administration-panel)
* [Adding to an existing plugin](#adding-to-an-existing-plugin)
* [Quick Start](#quick-start)

## Starting a plugin from scratch
The repository provides an template for starting out a plugin from the ground up. Simply clone the repo and add the `simple_plugin/` folder and `simple_plugin.php` file to your `/plugins/` folder of your GetSimple installation. Rename the folder and file to your likings (but make sure that they are consistent!), and rename the `SimplePlugin` class in `simple_plugin/plugin.php` to your own, suitable class name. For the rest of the tutorial, we will simply refer to `simple_plugin` and `SimplePlugin` for the sake of ease.

### Quick Start
Every plugin is different, so what is needed to "quick start" a plugin will vary wildly. Below are some of the usual things that you will want to do in order to start building the plugin.

#### Plugin registration
Edit the `SimplePlugin` class and modify the `info` method. It returns information about the plugin necessary for registration:

```php
class SimplePlugin extends GSUtilsPlugin {
  // ...

  // Provides (meta) information about plugin
  // @return (array)
  protected static function info() {
    return array(
      'name'    => 'Your Plugin Name',
      'version' => '0.1',
      'website' => 'http://your.website.com',
      'author'  => 'You',
      'desc'    => 'Your Plugin Description',
      'tab'     => 'pages',
    );
  }

  // ...
}
```

#### Administration Panel
Edit the `SimplePlugin` class and modify the `adminPanel` method. It renders the administration panel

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
  $title   = GSUtilsUI::title(self::i18n('PLUGIN_TITLE'));
  $content = GSUtilsUI::paragraph('This is the main page of your plugin');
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
  $errorMsg = GSUtilsUI::error(self::i18n('INIT_ERROR'));
?>

<!--title-->
<?php echo $title; ?>

<!--error message-->
<?php echo $errorMsg; ?>
```

## Adding to an existing plugin
Adding the core utility methods to your plugin is simple. Simply download the `your_plugin/gsutils.php` file (and any of the other utility files you might want) to your plugin's folder and `include` it/them where need be in your plugin (e.g. in the main `[plugin_name].php` file in the `/plugins/` folder).

```php
// Include this before other files that need the utilities!
include(GSPLUGINPATH . '[plugin_name]/gsutils.php');
// for building Admin UI:   include(GSPLUGINPATH . '[plugin_name]/gsutils.ui.php');
// for plugin registration: include(GSPLUGINPATH . '[plugin_name]/gsutils.plugin.php');
```

### Quick Start
If you are adding these utilities to an existing project, then it is best to read the API for the methods that you are most interested in using, and use them accordingly, rather than to restructure your whole plugin to fit the repository's example. Typical uses might include:

