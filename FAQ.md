## How can I deactivate parts of the plugin like the course module?

If you want to use only the course or the publication system of the plugin, so write the following in the wp-config.php of your WordPress installation:
```php
// For deactivating the course system:
define ('TEACHPRESS_COURSE_MODULE','disable');
// For deactivating the publication system:
define ('TEACHPRESS_PUBLICATION_MODULE','disable');
```