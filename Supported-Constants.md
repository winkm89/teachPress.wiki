The following table contains all constants which were used by teachPress. You can overwrite the values if you define the constants in the wp-config.php.

Example:
```php
// Set the teachPress menu entries under the comments menu entry
define('TEACHPRESS_MENU_POSITION', 25);
```

# System modules

### TEACHPRESS_COURSE_MODULE 
<p>Since: 5.0.0 | Default: true </p>
<p><b>Description:</b></p> 
Defines if the course module of teachPress is active or not
<hr/>

### TEACHPRESS_PUBLICATION_MODULE
<p>Since: 5.0.0 | Default: true </p>
<p><b>Description:</b></p> 
Defines if the publication module of teachPress is active

# System constants

### TEACHPRESS_ALTMETRIC_SUPPORT 
<p>Since: 6.0.0 | Default: false</p>
<p><b>Description:</b></p> 
Defines if if the altmetric support is available <b>(loads external sources)</b>
<hr/>

### TEACHPRESS_DOI_RESOLVER 
<p>Since: 6.2.0 | Default: https://dx.doi.org/ </p>
<p><b>Description:</b></p> 
Can overwrite the current DOI resolver URL
<hr/>

### TEACHPRESS_ERROR_REPORTING 
<p>Since: 5.0.13 | Default: false </p>
<p><b>Description:</b></p> 
Defines if the error reporting is active or not
<hr/>

### TEACHPRESS_FILE_LINK_CSS_CLASS 
<p>Since: 5.0.0 | Default: linksecure tp_file_link </p>
<p><b>Description:</b></p> 
Defines the CSS classes for file links which are inserted via the tinyMCE plugin
<hr/>

### TEACHPRESS_FOREIGN_KEY_CHECKS 
<p>Since: 5.0.16 | Default: true </p>
<p><b>Description:</b></p> 
Defines if foreign key checks are enabled or disabled, while adding database tables
<hr/>

### TEACHPRESS_LOAD_ACADEMICONS `new`
<p>Since: 6.3 | Default: true </p>
<p><b>Description:</b></p> 
Defines if teachPress loads the academicons font
<hr/>

### TEACHPRESS_LOAD_FONT_AWESOME `new`
<p>Since: 6.3 | Default: true </p>
<p><b>Description:</b></p> 
Defines if teachPress loads the font awesome fonts
<hr/>

### TEACHPRESS_MENU_POSITION `new`
<p>Since: 6.3 | Default: null </p>
<p><b>Description:</b></p> 
This value defines the position in the admin menu.
<p><b>Options:</b></p>
<ul>
<li>null --> position at the end of the default menu</li>
<li>int [0..99]  --> individual position</li>
For more see: [WordPress Developer Documentation](https://developer.wordpress.org/reference/functions/add_menu_page/#default-bottom-of-menu-structure)
</ul>
<p><b>Example:</b></p> 

```php 
// Set the teachPress menu entries under the comments menu entry
define('TEACHPRESS_MENU_POSITION', 25);
```

<hr/>

### TEACHPRESS_TEMPLATE_PATH
<p>Since: 6.0.0 | Default: plugin_dir_path(__FILE__) . 'templates/' </p>
<p><b>Description:</b></p> 
Defines if the publication module of teachPress is active
<hr/>

### TEACHPRESS_TIME_LIMIT
<p>Since: 5.0.0 | Default: 240 </p>
<p><b>Description:</b></p> 
Is used for PHP&#8217;s set_time_limit(). The plugin sets this value before an import or export of publications
<p><b>Example:</b></p> 

```php 
// Set the time limit to 320 Seconds
define('TEACHPRESS_TIME_LIMIT', 320); 
```

# Database tables

### TEACHPRESS_ARTEFACTS
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_artefacts.
<hr/>

### TEACHPRESS_ASSESSMENTS
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_assessments.
<hr/>

### TEACHPRESS_AUTHORS
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_authors.
<hr/>

### TEACHPRESS_COURSE_CAPABILITES
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_course_cababilites.
<hr/>

### TEACHPRESS_COURSE_DOCUMENTS
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_course_documents.
<hr/>

### TEACHPRESS_COURSE_META
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_course_meta.
<hr/>

### TEACHPRESS_COURSES
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_courses.
<hr/>

### TEACHPRESS_PUB
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_pub.
<hr/>

### TEACHPRESS_PUB
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_pub.
<hr/>

### TEACHPRESS_PUB_META
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_pub_meta.
<hr/>

### TEACHPRESS_REL_PUB_AUTH
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_rel_pub_auth. This is the relationship publications to authors.
<hr/>

### TEACHPRESS_RELATION
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_relation. This is the relationship tags to publications.
<hr/>

### TEACHPRESS_SETTINGS
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_settings.
<hr/>

### TEACHPRESS_SIGNUP
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_signup.
<hr/>

### TEACHPRESS_STUD
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_stud.
<hr/>

### TEACHPRESS_STUD_META
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_stud_meta.
<hr/>

### TEACHPRESS_TAGS
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_tags.
<hr/>

### TEACHPRESS_USER
<p>Since: 5.0.0</p>
<p><b>Description:</b></p> 
Defines the table name for teachpress_user.