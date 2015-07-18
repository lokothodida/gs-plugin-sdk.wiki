# Building an administration panel
The administration panel is the main port of user interaction for a GetSimple administrator. It should:

* Look as much like the core administration panel as possible
* Allow the administrator to change aspects of the plugin that you allow them to
* Inform the administrator of the status of any changes they make (e.g. tell them if they were successful, or if there were any errors)
* (If necessary) divide up blocks of logic into pages that can easily be navigated

The SDK allows you to achieve the above whilst abstracting you away from some of the hairier details of the implementation.

## Table of Contents
* [Setting up the `adminPanel`](#setting-up-the-adminpanel)
* [Rendering the simple pages](#rendering-the-simple-pages)
* [Rendering the settings page](#rendering-the-settings-page)

### Setting up the `adminPanel`
Assuming that you have your `Example` class, your task is to implement the `adminPanel` method. It is launched when the administration panel is rendered once the admin visits `/admin/load.php?id=example`.

```php
class Example extends GSPlugin {
  // ...

  // Renders the administration panel
  // @return (void)
  protected static function adminPanel() {
    // Implementation here!
  }

  // ...
}
```

The first thing you'll want to do is run any initialization processes. This means building the necessary data structures for your plugin to be useful. To that end, we will use `GSPluginUtils` to create the appropriate folders and xml files.

```php
protected static function adminPanel() {
  // Wrapping everything in a try block in case an error is thrown
  try {
    // Create directory /data/other/example/ if it doesn't exist
    // This also creates an .htaccess file for us that protects the folder
    // from being accessed by front-end users
    GSPluginUtils::mkDir('example/');

    // Now create a settings file with some default data
    // These are completely arbitrary settings: make them whatever you need
    GSPluginUtils::mkFile('example/settings', array(
      'height' => '200px',
      'width'  => '600px',
      // ...
    ));

    // ...
  } catch (Exception $error) {
    // Error handling if there was a problem creating the data structure
    // ...
  }
}
```

It would probably be wise to wrap this initialization into a private method so that it is absolutely clear what is happening:

```php
// Plugin initialization
private static function initializeSettings() {
  GSPluginUtils::mkDir('example/');

  GSPluginUtils::mkFile('example/settings', array(
    'height' => '200px',
    'width'  => '600px',
  ));
}

// Rendering the administration panel
protected static function adminPanel() {
  try {
    self::initializeSettings();

    // ...
  } catch (Exception $error) {
    // ...
  }
}
```

Now, assuming that the initialization was successful, we want to render the administration panel. In this panel, we will have 3 pages:

* A landing page which has general information about the plugin's use
* A settings page in which the admin can configure the plugin
* An error page that is shown when there is a catastrophic error (like the initialization failing)

To achieve this, we will define these pages in separate files in the `/example/admin/` folder: `main.php`, `settings.php` and `error.php`, and map the following urls to those `include` those files:

```
admin/load.php?id=example            --> main.php
admin/load.php?id=example&p=settings --> settings.php
admin/load.php?id=example&p=error    --> error.php
```

This will be done using the `adminRoute` method.

```php
protected static function adminPanel() {
  try {
    self::initializeSettings();

    // Map each of the urls
    self::adminRoute('',         'admin/main.php');
    self::adminRoute('settings', 'admin/settings.php');
    self::adminRoute('error',    'admin/error.php');
  } catch (Exception $error) {
    // ...
  }
}
```

The rendering of the correct page will be done after `adminPanel` finishes executing. Because of this, we can render a quick navigation menu at the top of the page:

```php
protected static function adminPanel() {
  try {
    self::initializeSettings();

    self::adminRoute('',         'admin/main.php');
    self::adminRoute('settings', 'admin/settings.php');
    self::adminRoute('error',    'admin/error.php');

    // Quicknav links
    $links = array(
      // Main
      array(
        'label' => self::i18n('MAIN'),
        'link' => self::getAdminUrl(''),
      ),
      // Settings
      array(
        'label' => self::i18n('SETTINGS'),
        'link' => self::getAdminUrl('settings'),
      )
    );

    // Rendering
    echo GSPluginUI::quicknav($links);
  } catch (Exception $error) {
    // ...
  }
}
```

Before we create the individual pages, we just need to handle the logic for an error being thrown. In this case, we'll just route to the error page.

```php
protected static function adminPanel() {
  try {
    // ...
  } catch (Exception $error) {
    // The first parameter being @false forces the admin/error.php page to render
    // regardless of the url served
    self::adminRoute(false, 'admin/error.php');
  }
}
```

Finally we can create the pages themselves.

### Rendering the simple pages
The main and error pages are static, and so are dead-easy to render with `GSPluginUI`.

##### Main page
```html+php
<?php
  // /example/admin/main.php
  $title   = GSPluginUI::title(self::i18n('PLUGIN_TITLE'));
  $content = GSPluginUI::paragraph(self::i18n('MAIN_MSG'));
?>

<!--title-->
<?php echo $title; ?>

<!--content-->
<?php echo $content; ?>
```

##### Initialization error page
```html+php
<?php
  // /example/admin/error.php
  $title    = GSPluginUI::title(self::i18n('ERROR'));
  $errorMsg = GSPluginUI::error(self::i18n('INIT_ERROR_MSG'));
?>

<!--title-->
<?php echo $title; ?>

<!--error message-->
<?php echo $errorMsg; ?>
```

### Rendering the settings page
The settings page is dynamic. It has a form with input fields which the administrator can fill with their own data, and when the submit button is hit, your plugin processes the data and saves the changes. Furthermore, since there is a state change in that case, we need to inform the administrator of the status of that change. We implement those features here.

```html+php
if (!empty($_POST)) {
  // If the form has been submitted, the data needs to be processed
}

// Render the form
// ...
```

We will focus on rendering the form first, and then processing the data.

```html+php
if (!empty($_POST)) {
  // ...
}

// Get the settings data
$settings = GSPluginUtils::getFile('example/settings');

// Build UI elements
$title = GSPluginUI::title(self::i18n('SETTINGS'));
$width = GSPluginUI::input(array(
  'name' => 'width',
  'value' => $settings['width'],
  'label' => self::i18n('WIDTH'),
);
$height = GSPluginUI::input(array(
  'name' => 'height',
  'value' => $settings['height'],
  'label' => self::i18n('HEIGHT'),
);
$submit = GSPluginUI::submit(self::i18n('SUBMIT'));

// Display the UI
?>

<?php echo $title; ?>

<form action="" method="post">
  <?php echo $width; ?>
  <?php echo $height; ?>
  <?php echo $submit; ?>
</form>
```

Now to process the data when the form has been submitted:

```html+php
if (!empty($_POST)) {
  // Get the new settings
  $settings = array();
  $settings['width'] = $_POST['width'];
  $settings['height'] = $_POST['height'];

  // Save them
  try {
    GSPluginUtils::saveFile('example/settings', $settings);

    // Render success message
    echo GSPluginUI::success(self::i18n('SETTINGS_SUCC'));
  } catch(Exception $error) {
    // Render the error message
    echo GSPluginUI::error(self::i18n('SETTINGS_ERROR'));
  }
}
```

With that, you have build your administration panel!