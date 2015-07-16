# Getting Started
There are two main ways to use this SDK.

1. [Building on top of the example plugin in the repository](#using-the-example-plugin)
2. [Adding the utility classes to your existing plugin](#using-the-utility-classes)

In both cases, you benefit from what is provided in the SDK. To begin, follow the link that is most relevant to your needs.

## Using the example plugin
Copy the contents of the repository to the `/plugins/` folder of your GetSimple installation. The file structure is explained in the README.

Rename `/sdk.php` and `/sdk/` to your likings (but ensure that they are consistent), and rename the `Plugin` class in the `/sdk/plugin.php` folder to your liking also. For the rest of the explanations in this repository, we will be assuming the original names for brevity (rather than `[your-plugin-name-here]`).

### Language configuration

The first thing you'll need to do is configure the basic language options for your plugin. This is done in two stages. First, set the default language by editing the `/sdk/plugin.php` file:

```php
class Plugin extends GSPDKPlugin {
  // ...

  // Sets the default language for the plugin
  // @return (string) default language
  protected static function defaultLang() {
    return 'en_US';   // set to your desired default language code
  }

  // ...
}
```

Next we ensure that there is a corresponding language file (in this case, `plugin/lang/en_US.php`), and populate the language file with some appropriate language strings to get you going.

```php
// /sdk/lang/en_US.php
$i18n = array(
  // 'FIXED_KEY'   => 'Value in desired language',
  'PLUGIN_TITLE'   => 'Plugin SDK',
  'PLUGIN_DESC'    => 'Development kit for GetSimple plugins',
  'MAIN_MSG'       => 'This is the main page',
  'ERROR'          => 'Error!',
  'INIT_ERROR_MSG' => 'There was a problem initializing the plugin.',
  // modify where appropriate/add as many as you need
);
```

### Plugin registration
Now we need to ensure that the immutable aspects of the plugin's information are registered with the installation. Edit the `info` method to do this:

```php
class Plugin extends GSPDKPlugin {
  // ...

  // Provides (meta) information about plugin
  // @return (array)
  protected static function info() {
    // Notice that we are using the Plugin classes's own i18n
    // method for the name and description so that they are
    // language-sensitive on the /plugins page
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

This is the minimum required to actually get the plugin off the ground. From here on, everything you do is dependent on the needs of the plugin. Check the below links for common actions you'll want to know how to do, and when in doubt, refer to the extensive [API](API) to understand what a method does.

### Common actions and help
* [Understanding the SDK's structure]()
* [How do I design the admin panel?]()
* [How do I create/edit/save data?]()
* [How do I create a front-end plugin?]()

## Using the utility classes
You can still benefit from the SDK without importing the whole repository. Copy the following files into your plugin's folder, and `include` them where necessary (in this order):

* `/sdk/lib/gspdkutils.php`
* `/sdk/lib/gspdkui.php`

The utility library is now available for use in your plugin. Check out the [common actions/help](#common-actions-and-help) list and the [API](API) for details and specific use-cases.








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