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

### `mvDir`

```php
// moves contents of /data/other/your_plugin/folder1 into /data_other/your_plugin/folder2
GSUtils::mvDir('your_plugin/folder1', 'your_plugin/folder2');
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
// moves /data/other/your_plugin/folder1/test.txt into /data/other/your_plugin/folder2
GSUtils::mvFile('your_plugin/folder1/test.txt', 'your_plugin/folder2');

// renames /data/other/your_plugin/folder1/test2.txt into /data/other/your_plugin/folder1/test3.txt
GSUtils::mvFile('your_plugin/folder1/test2.txt', 'your_plugin/folder1/test3.txt');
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

```php
// turns "Your String HERE" to "your-string-here"
$string = "Your String HERE";
$slug   = GSUtils::slug($string);
```

### `translit`

```php
// gets transliteration of some string in the current installation's language
$string      = /* likely from user input */;
$transString = GSUtils::translit($string);
```

## Fetching Site Information