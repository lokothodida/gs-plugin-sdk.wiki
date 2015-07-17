# Getting Started
There are two main ways to use this SDK.

1. [Building on top of the example plugin in the repository](#using-the-example-plugin)
2. [Adding the utility classes to your existing plugin](#using-the-utility-classes)

In both cases, you benefit from what is provided in the SDK. To begin, follow the link that is most relevant to your needs.

## Using the example plugin
Copy the contents of the repository to the `/plugins/` folder of your GetSimple installation. The file structure is explained in the README.

Rename `/example.php` and `/example/` to your likings (but ensure that they are consistent), and rename the `Example` class in the `/example/plugin.php` file to your liking also. For the rest of the explanations in this wiki, we will be assuming the original names for brevity (rather than `[your-plugin-name-here]`).

### Language configuration

The first thing you'll need to do is configure the basic language options for your plugin. This is done in two stages. First, set the default language by editing the `/example/plugin.php` file:

```php
class Example extends GSPlugin {
  // ...

  // Sets the default language for the plugin
  // @return (string) default language
  protected static function defaultLang() {
    return 'en_US';   // set to your desired default language code
  }

  // ...
}
```

Next we ensure that there is a corresponding language file (in this case, `/example/lang/en_US.php`), and populate the language file with some appropriate language strings to get you going.

```php
// /example/lang/en_US.php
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
class Example extends GSPlugin {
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
* [How do I design the admin panel?](Building-an-administration-panel)
* [How do I create/edit/save data?](Creating-and-saving-data)
* [How do I create a front-end plugin?](Building-front-end-pages)
* [Understanding the SDK's structure](https://github.com/lokothodida/gs-plugin-sdk/blob/master/example/README.md)

## Using the utility classes
You can still benefit from the SDK without importing the whole repository. Copy the following files into your plugin's folder, and `include` them where necessary (in this order):

* `/example/lib/gspluginutils.php`
* `/example/lib/gspluginui.php`

The utility library is now available for use in your plugin. Check out the [common actions/help](#common-actions-and-help) list and the [API](API) for details and specific use-cases.