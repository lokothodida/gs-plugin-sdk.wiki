# Blog Example
Below are code snippets that can be used to implement one's own simple blogging plugin. It is assumed that the following classes were made:

```php
class Blog extends GSUtilsPlugin {
  // ...
}
```

```php
class BlogUtils extends GSUtils {
  // ...

  // Fixes all data path references to /data/other/blog/
  protected static function dataPath() {
    return parent::dataPath() . '/blog/';
  }

  // ...
}
```

# Table of Contents
* [Back-end](#back-end)
  * [Initializing the directories](#initializing-the-directories)
  * [Creating an entry](#creating-an-entry)
  * [Editing an entry](#editing-an-entry)
  * [Renaming an entry](#renaming-an-entry)
  * [Deleting an entry](#deleting-an-entry)
* [Front-end](#front-end)
  * [Displaying list of entries](#displaying-list-of-entries)
  * [Displaying an entry](#displaying-an-entry)

# Back-end
```php
class Blog extends GSUtilsPlugin {
  // ...

  // Administration panel
  protected static function adminPanel() {
    try {
      // Initializing directories
      // Make /data/other/blog/ and /data/other/blog/entries/
      BlogUtils::mkDir('entries', true);

      // Route pages
      self::adminRoute('',       'admin/main.php');
      self::adminRoute('create', 'admin/create.php');
      self::adminRoute('edit',   'admin/edit.php');
      self::adminRoute('delete', 'admin/delete.php');
    } catch (Exception $error) {
      // Error handling if directory couldn't be made
      self::adminRoute(null, 'admin/error.php');
    }
  }

  // ...
}
```

## Creating a blog entry
```html+php
// /admin/create.php
if (empty($_POST)) {
  // Show entry creation form
  $heading      = GSUtilsUI::title(self::i18n('CREATE'));
  $entryTitle   = GSUtilsUI::inputTitle('title');
  $entryContent = GSUtilsUI::richTextEditor('content'); // CKEditor

  ?>

  <!--heading-->
  <?php echo $heading; ?>

  <!--form-->
  <form action="" method="post">
    <?php echo $entryTitle; ?>
    <?php echo $content; ?>
  </form>

  <?php
} else {
  // Submit data for creating an entry
  $slug    = GSUtils::slug($_POST['title']);
  $title   = GSUtils::clean($_POST['title']);
  $credate = GSUtils::time();
  $pubdate = $credate;
  $content = $_POST['content'];
  $file    = 'entries/' . $slug;

  try {
    // Create the file using the sanitized contents
    GSUtils::mkFile($file, array(
      'title'   => $title,
      'credate' => $credate,
      'content' => $content,
    ));

    $heading  = GSUtilsUI::title(self::i18n('SUCCESS'));
    $msg      = GSUtilsUI::success(self::i18n('ENTRY_CREATE_SUCC'));
    $redirect = BlogUtils::redirect('');
  } catch (Exception $error) {
    // Error handling if entry couldn't be created
    $heading  = GSUtilsUI::title(self::i18n('ERROR'));
    $msg      = GSUtilsUI::error(self::i18n('ENTRY_DEL_ERROR'));
    $redirect = BlogUtils::redirect('create');
  }
  ?>

  <!--heading-->
  <?php echo $heading; ?>

  <!--success message-->
  <?php echo $success; ?>

  <!--redirection script-->
  <?php echo $redirect; ?>

  <?php
}
```

## Editing an entry
```php
// Assuming the data is in the $_POST array, initialize the file contents
$slug    = GSUtils::slug($_POST['title']);
$title   = GSUtils::clean($_POST['title']);
$pubdate = $_POST['pubdate'];
$content = $_POST['content'];
$file    = 'your_blog/entries/' . $slug;

try {
  // Save the new data
  // @credate property will remain from when it was initially set
  GSUtils::saveFile($file, array(
    'title'   => $title,
    'pubdate' => $pubdate,
    'content' => $content,
  ));
} catch (Exception $error) {
  // Error handling if entry couldn't be edited/saved
}
```

## Renaming an entry
```php
// Assuming that the $_GET array has a suitable parameter, get the source/target filenames
$old     = GSUtils::slug($_GET['oldname']);
$new     = GSUtils::slug($_GET['newname']);
$oldfile = 'your_blog/entries/' . $old;
$newfile = 'your_blog/entries/' . $new;

try {
  // Rename
  GSUtils::mvFile($oldfile, $newfile);
} catch (Exception $error) {
  // Error handling if file couldn't be renamed
}
```

## Deleting an entry
```php
// Assuming that the $_GET array has a suitable parameter, get the filename
$slug = GSUtils::slug($_GET['entry']);
$file = 'your_blog/entries/' . $slug;

try {
  // Delete
  GSUtils::rmFile($file);
} catch (Exception $error) {
  // Error handling if file couldn't be deleted
}
```

# Front-end
## Displaying list of entries
```php
echo '<div class="entries">';

try {
  // Not an efficient solution as it parses all of the entries, but it
  // illustrates the concept
  // Get the entries
  $entries = GSUtils::getFiles('your_blog/entries/');

  // Do whatever sorting/pagination is necessary on them

  // Then display each entry
  foreach ($entries as $entry) {
    $title   = $entry['title'];
    $credate = $entry['credate'];
    $excerpt = GSUtils::excerpt($entry['content'], '50w');

    echo "
      <div class="entry">
        <h3>$title</h3>
        <span class="date">$credate</span>
        <div class="excerpt">$excerpt</div>
      </div>
    ";
  }
} catch(Exception $error) {
  // Error handling
}

echo '</div>';
```

## Displaying an entry
```php
// Assuming that the $_GET array has a suitable parameter, get the entry's filename
$slug = GSUtils::slug($_GET['entry']);
$file = 'your_blog/entries/' . $slug;

try {
  // Get the data
  $entry = GSUtils::getFile($file);
  $title   = $entry['title'];
  $credate = $entry['credate'];
  $content = $entry['content'];

  // Display the results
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