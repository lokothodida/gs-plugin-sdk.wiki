# API
The `GSUtils` object has a collection of methods aimed simplifying GetSimple plugin development. Accessing a method by the name `methodName` is done simply by the following:

```php
GSUtils::methodName(/* arguments */);
```
This API notes all of the methods in the core `GSUtils` object.

## Table of Contents
* [File/Folder Manipulation](#file-folder-manipulation)
* [String Manipulation](#string-manipulation)
* [Fetching Site Information](#fetching-site-information)

## File/Folder Manipulation
### `mkDir`
Creates a directory in `/data/other/`.
* `@param  (string) $dir` : directory name
* `@param  (int) $mode` : chmod permissions
* `@param  (bool) $recursive` : if TRUE then recursively creates directories if needed
* `@param  (mixed) $htaccess`
* `@return (bool)` : TRUE if directory exists or directory was successfully made

```php
// creates /data/other/your_plugin/ folder
GSUtils::mkDir('your_plugin');
```

### `rnDir`

```php
// renames /data/other/old_plugin to /data_other/new_plugin
GSUtils::rnDir('old_plugin', 'new_plugin');
```

### `mvDir`

```php
// moves contents of /data/other/old_plugin into /data_other/new_plugin
GSUtils::mvDir('old_plugin', 'new_plugin');
```

### `rmDir`

```php
// removes /data/other/your_plugin folder entirely
GSUtils::rmDir('your_plugin');
```

### `mkFile`

```php
// creates an empty text file in /data/other/your_plugin/test.txt
GSUtils::mkFile('your_plugin/test.txt');
```

### `mvFile`

```php
// moves /data/other/your_plugin/test.txt into /data/other/other_plugin/ folder
GSUtils::mkFile('your_plugin/test.txt', 'other_plugin/);
```

### `editFile`


### `rmFile`

```php
// deletes /data/other/your_plugin/test.txt
GSUtils::rmFile('your_plugin/test.txt');
```

## String Manipulation
### `clean`
### `slug`
### `translit`

## Fetching Site Information