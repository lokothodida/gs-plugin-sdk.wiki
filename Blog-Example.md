# Blog Example

## Initializing the directory/directories
```php
try {
  GSUtils::mkDir('your_blog/entries', true);
} catch (Exception $error) {
  // Error handling if directory couldn't be made
}
```

## Creating a blog entry
```php
// Assuming the data is in the $_POST array
$slug    = GSUtils::slug($_POST['title']);
$title   = GSUtils::clean($_POST['title']);
$credate = $_POST['credate'];
$content = $_POST['content'];
$file    = 'your_blog/entries/' . $slug;

GSUtils::mkFile($file, array(
  'title' => $title,
  'credate' => $credate,
  'content' => $content,
));
```

## Editing an entry
```php
// Assuming the data is in the $_POST array
$slug    = GSUtils::slug($_POST['title']);
$title   = GSUtils::clean($_POST['title']);
$credate = $_POST['credate'];
$content = $_POST['content'];
$file    = 'your_blog/entries/' . $slug;

GSUtils::saveFile($file, array(
  'title' => $title,
  'credate' => $credate,
  'content' => $content,
));
```

## Renaming an entry
```php
// Assuming that the $_GET array has a suitable parameter
$old     = GSUtils::slug($_GET['oldname']);
$new     = GSUtils::slug($_GET['newname']);
$oldfile = 'your_blog/entries/' . $old;
$newfile = 'your_blog/entries/' . $new;

try {
  GSUtils::mvFile($oldfile, $newfile);
} catch (Exception $error) {
  // Error handling if file couldn't be renamed
}
```

## Deleting an entry
```php
// Assuming that the $_GET array has a suitable parameter
$slug = GSUtils::slug($_GET['entry']);
$file = 'your_blog/entries/' . $slug;

try {
  GSUtils::rmFile($file);
} catch (Exception $error) {
  // Error handling if file couldn't be deleted
}
```

## Displaying entry information on the front end
```php
// Assuming that the $_GET array has a suitable parameter
$slug    = GSUtils::slug($_GET['entry']);
$file    = 'your_blog/entries/' . $slug;

try {
  $entry = GSUtils::getFile($file);
  $title = $entry['title'];
  $credate = $entry['credate'];
  $content = $entry['content'];

  echo "
     <div class="entry">
       <h3>$title</h3>
       <span class="date">$credate</span>
       <div class="content">$content</div>
     </div>
  ";

} catch (Exception $error) {
  // Error handling if the file doesn't exist
}
```