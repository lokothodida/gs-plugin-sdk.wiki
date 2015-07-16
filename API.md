# Core API
The `GSUtils` object has a collection of methods aimed simplifying GetSimple plugin development. Accessing a method by the name `methodName` is done simply by the following:

```php
GSUtils::methodName(/* arguments */);
```
This API notes all of the methods in the core `GSUtils` object.

## Table of Contents
* [Folder Manipulation](#folder-manipulation)
  * [`mkDir`](#mkdir)
  * [`cpDir`](#cpdir)
  * [`mvDir`](#mvdir)
  * [`rmDir`](#rmdir)
  * [`getDir`](#getdir)
  * [`dirExists`](#direxists)
* [File Manipulation](#file-manipulation)
  * [`mkFile`](#mkfile)
  * [`cpFile`](#cpfile)
  * [`mvFile`](#mvfile)
  * [`rmFile`](#rmfile)
  * [`getFile`](#getfile)
  * [`getFiles`](#getfiles)
  * [`saveFile`](#savefile)
  * [`fileExists`](#fileexists)
* [String Manipulation](#string-manipulation)
  * [`clean`](#clean)
  * [`slug`](#slug)
  * [`translit`](#translit)
  * [`excerpt`](#excerpt)
* [Fetching Site Information](#fetching-site-information)
  * [`getPages`](#getpages)
  * [`getTheme`](#gettheme)
  * [`getSetting`](#getsetting)

## Folder Manipulation
### `mkDir`
Create a directory in `/data/other/` (along with an .htaccess file)

| `@param` | `type` | default | desc |
|---|:---:|:---:|---|
| `$dir` | `string` | | directory name |
| `$mode` | `int` | `0755` | chmod permissions |
| `$recursive` | `bool` | `false` | if `true` then recursively creates sub-directories if needed |
| `$htaccess` | `mixed` | `true` | if `true`, creates .htaccess file with "Deny from all" config; if `false`, no .htaccess is created; otherwise the `string` contents of $htaccess are used as the config |
| **`@return`** | `bool` | | `true` if directory exists or directory was successfully made |

```php
// creates /data/other/your_plugin/ folder with a "Deny from all" htaccess file
GSUtils::mkDir('your_plugin');

// creates /data/other/other_plugin/ folder with an "Allow from all" htaccess file
GSUtils::mkDir('other_plugin', 0755, false, "Allow from all");
```

### `cpDir`
Copy a folder in `/data/other/`

| `@param` | `type` | default | desc |
|---|:---:|:---:|---|
| `$source` | `string` | | source directory |
| `$target` | `string` | | target directory |
| `$overwrite` | `bool` | | overwrite target directory files |
| **`@return`** | `bool` | | `true` if copy is successful |

```php
// copy contents of /data/other/your_plugin/folder1 into /data_other/your_plugin/folder2
GSUtils::cpDir('your_plugin/folder1', 'your_plugin/folder2');
```

### `mvDir`
Move a folder in `/data/other/`

| `@param` | `type` | default | desc |
|---|:---:|:---:|---|
| `$source` | `string` | | source directory |
| `$target` | `string` | | target directory |
| `$overwrite` | `bool` | | overwrite target directory files |
| **`@return`** | `bool` | | `true` if move is successful |

```php
// moves contents of /data/other/your_plugin/folder1 into /data_other/your_plugin/folder2
GSUtils::mvDir('your_plugin/folder1', 'your_plugin/folder2');
```

### `rmDir`

```php
// removes /data/other/your_plugin folder entirely
GSUtils::rmDir('your_plugin', true);
```

### `getDir`

| `@param` | `type` | default | desc |
|---|:---:|:---:|---|
| `$dir` | `string` | | directory |
| `$recursive` | `bool` | `false` | if `true`, returns info about sub-directories as well |
| **`@return`** | `bool` | | `true` if move is successful |

```php
// get array of contents (filenames) of /data/other/your_plugin/
GSUtils::getDir('your_plugin/');

// get array of contents (filenames) of /data/other/your_plugin/, including sub-folders
GSUtils::getDir('your_plugin/', true);
```

### `dirExists`

```php
// returns TRUE if /data/other/your_plugin exists
GSUtils::dirExists('your_plugin/');
```

## File Manipulation
### `mkFile`

```php
// creates an empty text file in /data/other/your_plugin/test.txt
GSUtils::mkFile('your_plugin/test.txt');
```

### `cpFile`

```php
// copy /data/other/your_plugin/folder1/test.txt into /data/other/your_plugin/folder2
GSUtils::cpFile('your_plugin/folder1/test.txt', 'your_plugin/folder2');
```

### `mvFile`

```php
// moves /data/other/your_plugin/folder1/test.txt into /data/other/your_plugin/folder2
GSUtils::mvFile('your_plugin/folder1/test.txt', 'your_plugin/folder2');

// renames /data/other/your_plugin/folder1/test2.txt into /data/other/your_plugin/folder1/test3.txt
GSUtils::mvFile('your_plugin/folder1/test2.txt', 'your_plugin/folder1/test3.txt');
```

### `getFile`

```php
// gets (string) contents of /data/other/your_plugin/test1.txt
$test1 = GSUtils::getFile('your_plugin/test1.txt');

// gets (array) contents of /data/other/your_plugin/test2.xml
$test2 = GSUtils::getFile('your_plugin/test2');
```

### `getFiles`

```php
// todo
```

### `saveFile`

```php
// Saves (string) contents to /data/other/your_plugin/test1.txt
GSUtils::saveFile('your_plugin/test1.txt', 'Some text');

// Saves(array) contents to /data/other/your_plugin/test2.xml
// Text is escaped
GSUtils::saveFile('your_plugin/test2', array(
  'title'    => 'Some title',
  'subtitle' => 'Some subtitle',
  'contents' => 'Content for you',
));
```


### `rmFile`

```php
// deletes /data/other/your_plugin/test.txt
GSUtils::rmFile('your_plugin/test.txt');
```

### `fileExists`

```php
// returns TRUE if /data/other/your_plugin/test.txt exists
GSUtils::fileExists('your_plugin/test.txt');
```

## String Manipulation
### `clean`

```php
// removes HTML tags and slashes and decodes entities
$cleanString = GSUtils::clean($string);
```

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

### `excerpt`

```php
// todo
```

## Fetching Site Information
### `getPages`
### `getTheme`
### `getSetting`
### `getUser`