# Getting Started

NEED REFACTOR FOR SDK RENAME

## Table of Contents
* [Starting a plugin from scratch](#starting-a-plugin-from-scratch)
  * [Quick Start](#quick-start)
    * [Language configuration](#language-configuration)
    * [Plugin registration](#plugin-registration)
    * [Administration panel](#administration-panel)
* [Adding to an existing plugin](#adding-to-an-existing-plugin)
  * [Quick Start](#quick-start-1)

## Starting a plugin from scratch
The repository provides a template for starting out a plugin from the ground up. Simply clone the repo and add the `simple_plugin/` folder and `simple_plugin.php` file to your `/plugins/` folder of your GetSimple installation. Rename the folder and file to your likings (but make sure that they are consistent!), and rename the `SimplePlugin` class in `simple_plugin/plugin.php` to your own, suitable class name. For the rest of the tutorial, we will refer to `simple_plugin` and `SimplePlugin` for the sake of ease.

This is the structure of the project that you will have:

```
- plugin.php
- plugin (directory)
  - .htaccess (with one line: Deny from all)
  - index.php
  - lang (directory) 
    - .htaccess (with one line: Deny from all)
    - en_US.php
  - js (directory)
    - .htaccess (with one line: Allow from all)
  - css (directory)
    - .htaccess (with one line: Allow from all)
  - img (directory)
    - .htaccess (with one line: Allow from all)
  - admin (directory)
    - main.php
    - settings.php
    - error.php
  - pages (directory)
    - .htaccess (with one line: Deny from all)
    - main.php
  - lib (directory)
    - .htaccess (with one line: Deny from all)
    - gsutils.php
    - gsutilsui.php
    - gsutilsplugin.php
```

### Quick Start
Every plugin is different, so what is needed to "quick start" a plugin will vary. Below are some of the usual things that you will want to do in order to start building the plugin.

#### Language configuration
Set the default language by editing the `SimplePlugin` class's `defaultLang` method:

```php
class SimplePlugin extends GSUtilsPlugin {
  // ...

  // Sets the default language for the plugin
  // @return (string) default language
  protected static function defaultLang() {
    return 'en_US';   // assumes there is a language file called simple_plugin/lang/en_US.php
  }

  // ...
}
```

Language files are stored in the `simple_plugin/lang/` directory. They consist of arrays like the following:

```php
// simple_plugin/lang/en_US.php
$i18n = array(
  // 'FIXED_KEY'   => 'Value in desired language',
  'PLUGIN_TITLE'   => 'Your Plugin Title',
  'PLUGIN_DESC'    => 'Your Plugin description',
  'MAIN_MSG'       => 'This is the main page',
  'ERROR'          => 'Error!',
  'INIT_ERROR_MSG' => 'There was a problem initializing the plugin.',
  // ...
);
```

Accessing an i18n string from within the `SimplePlugin` class is done by calling the `i18n` method from said class:

```php
// Using the full class name; necessary if the i18n function is used outside
// of the class definition
$i18nTitle = SimplePlugin::i18n('PLUGIN_TITLE');

// Using 'self' so the class name isn't explicitly referenced; this is safe
// to do inside the class definition
$i18nTitle = self::i18n('PLUGIN_TITLE');

// Echos the string
self::i18n('PLUGIN_TITLE', true);
```

#### Plugin registration
Edit the `SimplePlugin` class and modify the `info` method. It returns information about the plugin that is necessary for registration:

```php
class SimplePlugin extends GSUtilsPlugin {
  // ...

  // Provides (meta) information about plugin
  // @return (array)
  protected static function info() {
    // Notice that we are using SimplePlugin's i18n method for the name
    // and description so that they are not hard-coded and are language-
    // sensitive in the /plugins page
    return array(
      'name'    => self::i18n('PLUGIN_TITLE'),
      'version' => '0.1',
      'website' => 'http://your.website.com',
      'author'  => 'You',
      'desc'    => self::i18n('PLUGIN_DESC'),
      'tab'     => 'pages',
    );
  }

  // ...
}
```

#### Administration Panel
Edit the `SimplePlugin` class and modify the `adminPanel` method. It defines and renders the administration panel for your plugin.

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

## Adding to an existing plugin
Adding the core utility methods to your plugin is simple. Download the `gsutils.php` file (and any of the other utility files you might want) to your plugin's folder and `include` it/them where need be in your plugin (e.g. in the main `[plugin_name].php` file in the `/plugins/` folder).

```php
// Include this before other files that need the utilities!
include(GSPLUGINPATH . '[plugin_name]/gsutils.php');
// for building Admin UI:   include(GSPLUGINPATH . '[plugin_name]/gsutils.ui.php');
// for plugin registration: include(GSPLUGINPATH . '[plugin_name]/gsutils.plugin.php');
```

### Quick Start
If you are adding these utilities to an existing project, then it is best to read the API for the methods that you are most interested in using, and use them accordingly, rather than to restructure your whole plugin to fit the repository's example. Typical uses might include:

```php
// TODO
```