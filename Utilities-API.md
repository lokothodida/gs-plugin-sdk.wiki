## Utilities
```php
// Initialize
$utils = new GSUtils($args);
// or
$utils = gs_utils($args);
```
### __construct
Initializes the object
```php
/*
 * @param (array)  $args
 *   @key (string) id     plugin id
 */
$utils = new GSUtils(array(
  'id' => 'your_plugin',
));
```

### mkdir
Makes a directory in the `data/other` directory.

```php
/*
 * @param (string) $directory
 * @param (int)    $mode = 0755
 */
// Creates /data/other/your_plugin/pages with a "Deny from all" .htaccess file
$utils->mkdir('pages');
```


## DEPRECATED

The `GSPluginUtils` singleton class is the utility belt of the SDK. It provides a collection of useful methods for simplifying common back-end development actions.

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
GSPluginUtils::mkDir('your_plugin');

// creates /data/other/other_plugin/ folder with an "Allow from all" htaccess file
GSPluginUtils::mkDir('other_plugin', 0755, false, "Allow from all");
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
GSPluginUtils::cpDir('your_plugin/folder1', 'your_plugin/folder2');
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
GSPluginUtils::mvDir('your_plugin/folder1', 'your_plugin/folder2');
```

### `rmDir`
Remove a folder in `data/other`

| `@param` | `type` | default | desc |
|---|:---:|:---:|---|
| `$dir` | `string` | | directory |
| `$force` | `bool` | `false` | if `true`, removes directory even if there are files/subfolders; otherwise throws error |
| **`@return`** | `bool` | | `true` if deletion is successful |

```php
// removes /data/other/your_plugin folder entirely
GSPluginUtils::rmDir('your_plugin', true);
```

### `getDir`
Get a list of the directories/files in a folder in `data/other`.

| `@param` | `type` | default | desc |
|---|:---:|:---:|---|
| `$dir` | `string` | | directory |
| `$nesting` | `int` | `1` | how far deep the sub-folders should be shown |
| **`@return`** | `array` | | the list of files/directories |

```php
// get array of contents (filenames) of /data/other/your_plugin/
GSPluginUtils::getDir('your_plugin/');

// get array of contents (filenames) of /data/other/your_plugin/, up to 4 levels deep
GSPluginUtils::getDir('your_plugin/', 4);
```

### `dirExists`
Check if a directory in `data/other` exists.

| `@param` | `type` | default | desc |
|---|:---:|:---:|---|
| `$dir` | `string` | | directory |
| **`@return`** | `boolean` | | `true` if the  |

```php
// returns TRUE if /data/other/your_plugin exists
GSPluginUtils::dirExists('your_plugin/');
```

## File Manipulation
### `mkFile`
Create a file in `data/other`. If a file format is specified, the data will be saved plainly and without validation. If the file format is not specified and the data is an array, the data will be saved as an XML file and HTML characters will be escaped.

| `@param` | `type` | default | desc |
|---|:---:|:---:|---|
| `$file` | `string` | | file |
| `$data` | `mixed` | `null` | file contents; if `array` then structure will be parsed into XML |
| **`@return`** | `array` | | the list of files/directories |
| **`@throws`** | `Exception` | | if file exists or couldn't write to folder |

```php
// creates an empty text file in /data/other/your_plugin/test.txt
GSPluginUtils::mkFile('your_plugin/test.txt');

// creates an xml file in /data/other/your_plugin/test.xml
GSPluginUtils::mkFile('your_plugin/test/, array(
  'title' => 'Some title',
  'contents' => 'With contents',
));
```

### `cpFile`
Copy file from one directory to another.

```php
// copy /data/other/your_plugin/folder1/test.txt into /data/other/your_plugin/folder2
GSPluginUtils::cpFile('your_plugin/folder1/test.txt', 'your_plugin/folder2');
```

### `mvFile`
Move file from one directory to another.

```php
// moves /data/other/your_plugin/folder1/test.txt into /data/other/your_plugin/folder2
GSPluginUtils::mvFile('your_plugin/folder1/test.txt', 'your_plugin/folder2');

// renames /data/other/your_plugin/folder1/test2.txt into /data/other/your_plugin/folder1/test3.txt
GSPluginUtils::mvFile('your_plugin/folder1/test2.txt', 'your_plugin/folder1/test3.txt');
```

### `getFile`
Get (string) contents of a file. If the file is XML, structure will be parsed and an array will be returned (of the same form as you would input with `mkFile`).

```php
// gets (string) contents of /data/other/your_plugin/test1.txt
$testTxt = GSPluginUtils::getFile('your_plugin/test1.txt');

// gets (array) contents of /data/other/your_plugin/test.xml
$testXml = GSPluginUtils::getFile('your_plugin/test2');
// $testXml['title'] == 'Some title'
```

### `getFiles`
Gets file data (as an `array`) for a directory in `/data/other`.

```php
// todo
```

### `saveFile`

```php
// Saves (string) contents to /data/other/your_plugin/test1.txt
GSPluginUtils::saveFile('your_plugin/test1.txt', 'Some text');

// Saves(array) contents to /data/other/your_plugin/test2.xml
// Text is escaped
GSPluginUtils::saveFile('your_plugin/test2', array(
  'title'    => 'Some title',
  'subtitle' => 'Some subtitle',
  'contents' => 'Content for you',
));
```


### `rmFile`

```php
// deletes /data/other/your_plugin/test.txt
GSPluginUtils::rmFile('your_plugin/test.txt');
```

### `fileExists`

```php
// returns TRUE if /data/other/your_plugin/test.txt exists
GSPluginUtils::fileExists('your_plugin/test.txt');
```

## String Manipulation
### `clean`

```php
// removes HTML tags and slashes and decodes entities
$cleanString = GSPluginUtils::clean($string);
```

### `slug`

```php
// turns "Your String HERE" to "your-string-here"
$string = "Your String HERE";
$slug   = GSPluginUtils::slug($string);
```

### `translit`

```php
// gets transliteration of some string in the current installation's language
$string      = /* likely from user input */;
$transString = GSPluginUtils::translit($string);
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