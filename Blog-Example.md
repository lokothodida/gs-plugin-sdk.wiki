# Blog Example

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

## Renaming an entry

## Deleting an entry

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

} catch ($error) {
  // Error handling if the file doesn't exist
}
```