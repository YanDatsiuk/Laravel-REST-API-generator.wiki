
## Best practice for table and column naming conventions.
* For table names use prefix `"tb_"`. If your table names doesn't have prefix, please change in configuration file `rest-api-generator.php` value `'db_table_prefix' => ''`.
* Use a plural form of noun in your table names. Example: `tb_users`.
* Use a singular form of noun in your pivot table names. Example: `tb_post_tag`.
* Use underscore (`_`), as a divider for your pivot table.  

## About relations and foreign keys.
Set all foreign keys before REST API project generation. If your database will have configured proper foreign keys - in the generated code you'll get out the box:
* relation in models
* ability to load related model via GET request `.../models?include[]=relatedModel`. Example: `some-domain.dev/api/v1/posts?include[]=author`.

