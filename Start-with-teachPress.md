## Starting with publications
After the installation of the plugin you will find a new "Publications" menu in the WordPress admin area.

![Publication Menu in WordPress](https://mtrv.files.wordpress.com/2019/11/starting_with_tp_pub_001.png)

You have now two options in the plugin to add new publications: 
1. You can manually add them like a new post or page. Go to the "Add new" section in the "Publications" menu. Fill up the fields, you need and click the "Create" button.

![Add New section for Publications](https://mtrv.files.wordpress.com/2019/11/starting_with_tp_pub_003.jpg)

2. You can use the bibtex importer. Go to the "Import/Export" section in the "Publications" menu. Next, copy a bibtex entry to the text area or choice a bibtex file and select the import options. After that, click on "Import" and teachPress will save the data to his database.

![The Import section for publications](https://mtrv.files.wordpress.com/2019/11/starting_with_tp_pub_002.jpg)

Now, go back to the "Publications" main menu of teachPress and you will see your first publication.

![Publication Main Menu](https://mtrv.files.wordpress.com/2019/11/starting_with_tp_pub_004.jpg)

The next step after adding the first publication is to bring a publication list to a page (or post) on your website.
For that, create a new page an write `[tpcloud]` or `[tplist]` in the editor.

![Adding new publication list](https://mtrv.files.wordpress.com/2019/11/starting_with_tp_pub_005.jpg)

Save the page now and have a look to the page/post on your website. You will see your publication list:

![Publication List](https://mtrv.files.wordpress.com/2009/09/tp60_pub_example.png)

## Some basic options for the publication lists
teachPress supports a number of options/parameters for each shortcode. For a full documantation, please visit the [shortcode section](https://github.com/winkm89/teachPress/wiki#shortcodes) of this wiki. In the following you will find some basic options for the publication list:

### Publication list with images
```
[tpcloud image="left" image_size="70"]
```
![Publication list with images](https://mtrv.files.wordpress.com/2016/06/teachpress_51_tplist1.png)

### Numbered Publication list
```
[tplist style="numbered_desc"]
```
![Publication list with descending numbers](https://mtrv.files.wordpress.com/2019/11/starting_with_tp_006.png)

### Publication list with search field an filters ###
```
[tpsearch show_tags_as="pulldown" show_user_filter="1" show_type_filter="1" show_author_filter="1" show_year_filter="1"]
```
If you want to hide the list of publications by default, you can add the option `use_as_filter="0"`
![Publication list with search field an filters](https://mtrv.files.wordpress.com/2019/11/tpsearch_v7.png)

### Publication list without tags
```
[tpcloud show_tags_as="none"]
```

### Publication list with tags as dropdown
```
[tpcloud show_tags_as="pulldown"]
```

### Publication list without user filter
```
[tpcloud show_user_filter="0"]
```

## Starting with courses
The course section works similar to the publication section: Add a course over the backend menu and write one of the shortcodes into a page or post:

For course lists:
`[tpcourselist]`

For the enrollment system:
`[tpenrollments]`