## How can I deactivate parts of the plugin like the course module?

If you want to use only the course or the publication system of the plugin, so write the following in the wp-config.php file of your WordPress installation:
```php
// For deactivating the course system:
define ('TEACHPRESS_COURSE_MODULE','disable');
// For deactivating the publication system:
define ('TEACHPRESS_PUBLICATION_MODULE','disable');
```

## Why is Altmetric support not available by default and how I can change that?

The Altmetric support needs external sources from third party servers. I don't want that teachPress loads this by default. You can activate the altmetric support if you write the following in the wp-config.php file of your WordPress installation:
```php
// For activate loading of external sources for Altmetric support:
define ('TEACHPRESS_ALTMETRIC_SUPPORT',true);
```
