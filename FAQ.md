## How can I hide the tags, when I use the [tpcloud] shortcode?
Use the shortcode with the following parameters: `[tp_cloud show_tags_as="none"]`

## How can I add longer course desciptions?
Write a long course desciption as normal WordPress pages and add this page as related content to the course.

## How can I display images in publication lists?
An example: 
`[tplist image="left" image_size="70"]`
**Important:** You must specify both image parameters.

## How can I protect course documents?
The plugin saves course documents in your WordPress upload directory under /teachpress/*course_id*. You can add a protection for this directory with a .htaccess file without influence to your normal media files.

## How can I deactivate parts of the plugin like the course module?

If you want to use only the course or the publication system of the plugin, so write the following in the wp-config.php file of your WordPress installation:
```php
// For deactivating the course system:
define ('TEACHPRESS_COURSE_MODULE',false);

// For deactivating the publication system:
define ('TEACHPRESS_PUBLICATION_MODULE',false);
```

## How can I change the position of the teachPress menu entries in the admin area?
Therefore write one of the following snippets in the wp-config.php file of your WordPress installation.
```php
// Example: Set the teachPress menu entries under the comments menu entry
define('TEACHPRESS_MENU_POSITION', 25);

// Example: Set the teachPress menu entries under the dashboard entry
define('TEACHPRESS_MENU_POSITION', 2);
```
For a list of possible positions, have a look to the [WordPress Developer Documentation](https://developer.wordpress.org/reference/functions/add_menu_page/#default-bottom-of-menu-structure).

## How can I prevent loading of Font Awesome or Academicons?
If your theme already uses Font Awesome fonts o the Academicons font, then you can deactivate the loading in teachPress. 
Therefore write the following in the wp-config.php file of your WordPress installation:
```php
// For deactivating font awesome:
define ('TEACHPRESS_LOAD_ACADEMICONS',false);
// For deactivating academicons:
define ('TEACHPRESS_LOAD_FONT_AWESOME',false);
```

## How can I change the directory of teachPress templates?

If you want to change the directory of teachPress templates, so write the following at the beginning of the `/* Includes */` part in the `wp-content/plugins/teachpress/teachpress.php` file:

```php
// For changing the teachPress template directory (moving it to wp-content/uploads/)
$tp_upload_dir = wp_upload_dir();
define ('TEACHPRESS_TEMPLATE_PATH', $tp_upload_dir['basedir'] . '/teachpress/templates/');
define ('TEACHPRESS_TEMPLATE_URL', $tp_upload_dir['baseurl'] . '/teachpress/templates/');
```

Don't forget to copy all files from the default directory to the new one! 

**Please note:** Changes in the `teachPress.php` file doesn't survive a plugin update, which is the bad thing on the WordPress update system. So you have to change this after every update or you define the constants in the `wp-config.php`. But, there is also a problem:` wp_upload_dir()` can't be used in the `wp-config.php` file. So, you have to write the basic directory path manually, which looks like in this example:
```php
// For changing the teachPress template directory (moving it to wp-content/uploads/)
// Paths needs to be configured manually
define ('TEACHPRESS_TEMPLATE_PATH', dirname(__FILE__) . '/wp-content/uploads/teachpress/templates/');
define ('TEACHPRESS_TEMPLATE_URL', '/wp-content/uploads/teachpress/templates/');
```

## Why is Altmetric support not available by default and how I can change that?

The Altmetric support needs external sources from third party servers. I don't want that teachPress loads this by default. You can activate the altmetric support if you write the following in the `wp-config.php` file of your WordPress installation:
```php
// For activate loading of external sources for Altmetric support:
define ('TEACHPRESS_ALTMETRIC_SUPPORT',true);
```

After that, you can use the shortcode parameters to activate the altmetric support:
```
[tpcloud show_altmetric_entry="1" show_altmetric_donut="1" ]
[tplist show_altmetric_entry="1" show_altmetric_donut="1" ]
```
If a publication has a DOI number, then the "Altmetric" tab should now be visible.