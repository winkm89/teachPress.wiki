The following table contains all constants which were used by teachPress. You can overwrite the values if you define the constants in the wp-config.php.

<table style="width:100%;" cellpadding="10">
<thead>
<tr>
<th>Constant</th>
<th>Since</th>
<th>Default Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="4"><strong>System constants</strong></td>
</tr>
<tr>
<td>TEACHPRESS_ALTMETRIC_SUPPORT</td>
<td>6.0.0</td>
<td>false</td>
<td>Defines if if the altmetric support is available <b>(loads external sources)</b></td>
</tr>
<tr>
<td>TEACHPRESS_COURSE_MODULE</td>
<td>5.0.0</td>
<td>true</td>
<td>Defines if the course module of teachPress is active</td>
</tr>
<tr>
<td>TEACHPRESS_DOI_RESOLVER</td>
<td>6.2.0</td>
<td>https://dx.doi.org/</td>
<td>Can overwrite the current DOI resolver URL</td>
</tr>
<tr>
<tr>
<td>TEACHPRESS_ERROR_REPORTING</td>
<td>5.0.13</td>
<td>false</td>
<td>Defines if the error reporting is active or not</td>
</tr>
<tr>
<td>TEACHPRESS_FILE_LINK_CSS_CLASS</td>
<td>5.0.0</td>
<td>linksecure tp_file_link</td>
<td>Defines the CSS classes for file links which are inserted via the tinyMCE plugin</td>
</tr>
<tr>
<td>TEACHPRESS_FOREIGN_KEY_CHECKS</td>
<td>5.0.16</td>
<td>true</td>
<td>Defines if foreign key checks are enabled or disabled, while adding database tables</td>
</tr>
<tr>
<td>TEACHPRESS_LOAD_ACADEMICONS</td>
<td>6.3</td>
<td>true</td>
<td>Defines if teachPress loads the academicons font</td>
</tr>
<tr>
<tr>
<td>TEACHPRESS_LOAD_FONT_AWESOME</td>
<td>6.3</td>
<td>true</td>
<td>Defines if teachPress loads the font awesome fonts</td>
</tr>
<tr>
<td>TEACHPRESS_MENU_POSITION</td>
<td>6.3</td>
<td>null</td>
<td>This value defines the position in the admin menu. <br/> 
Options:<br/>
<ul>
<li>null --> position at the end of the default menu</li>
<li>int [0..99]  --> individual position</li>
For more see: [WordPress Developer Documentation](https://developer.wordpress.org/reference/functions/add_menu_page/#default-bottom-of-menu-structure)</td>
</tr>
<tr>
<td>TEACHPRESS_PUBLICATION_MODULE</td>
<td>5.0.0</td>
<td>true</td>
<td>Defines if the publication module of teachPress is active</td>
</tr>
<tr>
<td>TEACHPRESS_TEMPLATE_PATH</td>
<td>6.0.0</td>
<td>plugin_dir_path(__FILE__) . 'templates/'</td>
<td>Defines if the publication module of teachPress is active</td>
</tr>
<tr>
<td>TEACHPRESS_TEMPLATE_URL</td>
<td>6.0.0</td>
<td>plugins_url() . '/teachpress/templates/</td>
<td>Defines if the publication module of teachPress is active</td>
</tr>
<tr>
<td>TEACHPRESS_TIME_LIMIT</td>
<td>5.0.0</td>
<td>240</td>
<td>Is used for PHP&#8217;s set_time_limit(). The plugin sets this value before an import or export of publications</td>
</tr>
<td colspan="4"><strong>Tables</strong></td>
</tr>
<tr>
<td>TEACHPRESS_ARTEFACTS</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_artefacts.</td>
</tr>
<tr>
<td>TEACHPRESS_ASSESSMENTS</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_assessments.</td>
</tr>
<tr>
<td>TEACHPRESS_AUTHORS</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_authors.</td>
</tr>
<tr>
<td>TEACHPRESS_COURSE_CAPABILITES</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_course_cababilites.</td>
</tr>
<tr>
<td>TEACHPRESS_COURSE_DOCUMENTS</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_course_documents.</td>
</tr>
<tr>
<td>TEACHPRESS_COURSE_META</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_course_meta.</td>
</tr>
<tr>
<td>TEACHPRESS_COURSES</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_courses.</td>
</tr>
<tr>
<td>TEACHPRESS_PUB</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_pub.</td>
</tr>
<tr>
<td>TEACHPRESS_PUB_META</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_pub_meta.</td>
</tr>
<tr>
<td>TEACHPRESS_REL_PUB_AUTH</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_rel_pub_auth. This is the relationship publications to authors.</td>
</tr>
<tr>
<td>TEACHPRESS_RELATION</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_relation. This is the relationship tags to publications.</td>
</tr>
<tr>
<td>TEACHPRESS_SETTINGS</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_settings.</td>
</tr>
<tr>
<td>TEACHPRESS_SIGNUP</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_signups.</td>
</tr>
<tr>
<td>TEACHPRESS_STUD</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_stud.</td>
</tr>
<tr>
<td>TEACHPRESS_STUD_META</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_stud_meta.</td>
</tr>
<tr>
<td>TEACHPRESS_TAGS</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_tags.</td>
</tr>
<tr>
<td>TEACHPRESS_USER</td>
<td>5.0.0</td>
<td></td>
<td>Defines the table name for teachpress_user. This is the relationship publications to users.</td>
</tr>
</tbody>
</table>