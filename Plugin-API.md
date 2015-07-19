# Plugin API

The `GSPlugin` singleton class acts as an abstraction for initializing and registering your plugin. It provides a collection of methods and interfaces to make the registration easier, as well as interfaces (which you should implement).

The class is used by extending it with your own:

```php
class Example extends GSPlugin {
  // ...
}
```

`Example` now inherits all of `GSPlugin`'s methods, and you are now free to implement the interfaces with the help of those methods.

# Table of Contents
* [Methods](#methods)
  * [`i18n`](#i18n)
  * [`adminPath`](#adminpath)
  * [`adminRoute`](#adminroute)
  * [`frontPath`](#frontpath)
  * [`frontRoute`](#frontroute)
* [Interfaces](#interfaces)
  * [`adminTab`](#admintab)
  * [`adminPanel`](#adminpanel)
  * [`adminSidebar`](#adminsidebar)
  * [`frontPages`](#frontpages)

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