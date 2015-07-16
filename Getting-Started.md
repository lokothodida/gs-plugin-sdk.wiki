# Installation
## Table of Contents
* [Starting a plugin from scratch](#starting-a-plugin-from-scratch)
* [Adding to an existing plugin](#adding-to-an-existing-plugin)
* [Quick Start](#quick-start)

## Starting a plugin from scratch
The repository provides an template for starting out a plugin from the ground up. Simply clone the repo and add the `your_plugin/` folder and `your_plugin.php` file to your `/plugins/` folder of your GetSimple installation.

## Adding to an existing plugin
Adding the core utility methods to your plugin is simple. Simply download the `your_plugin/gsutils.php` file to your plugin's folder and `include` it where need be in your plugin (e.g. in the main `[plugin_name].php` file in the `/plugins/` folder).

```php
include(GSPLUGINPATH . '[plugin_name]/gsutils.php');
```

## Quick Start