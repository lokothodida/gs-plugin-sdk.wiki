# Plugin API

The `GSUtilsPlugin` object acts as an interface for registering your plugin and its hooks/filters. It is meant to be extended so that you can implement the various procedures that you want to run.

# Table of Contents
* [Usage](#usage)
* [Hooks](#hooks)
  * [`adminPanel`](#adminpanel)
* [Filters](#filters)

## Usage
* Drop the `gsutils.plugin.php` file into your plugin's folder (e.g. in `/plugins/your_plugin/`).
* Extend the class `GSUtilsPlugin` with your own:

```php
// /plugins/your_plugin/plugin.php
class YourPlugin extends GSUtilsPlugin {
  // ...
}
```

* Implement the necessary methods (as shown in the rest of this API)
* In your plugin's main PHP file (in `/plugins/`), include the following code:

```php
// Include the class files (and any other necessary files)
include(GSPLUGINPATH . 'your_plugin/gsutils.plugin.php');
include(GSPLUGINPATH . 'your_plugin/plugin.php');

// Register the plugin with the correct id
YourPlugin::register('your_plugin');
```
## Helper methods
### `path`
### `i18n`
### `route`
### `autoload`

## Hooks
### `adminPanel`

## Filters