When you plan to work with individual record, Active Record pattern allows you easily access and modify the data and then store it back if necessary. A typical Active Record pattern comes with a few warnings and if ignored - you will harm performance of your application:

 - Only use Active Record for individual record access.
 - To access multiple records (e.g. calculate totals), use [derived queries](Derived-Queries). 
 - To modify multiple records (e.g. change status), use [query building](Query-Building).

Our library has three major differences in our implementation of Active Record:

 - We only Active Record to access [business models](Business-Models), you cannot access tables/fields directly.
 - We never map your records into dummy objects with properties. We re-use same model record to load data.
 - You have to explicitly load() or save() your record data.

Continuing with examples from [business model section](Business-Models), you should be able to run the following code:

```
$m = $db->add('Model_Admin');
$m->load(10);

if ($m['can_edit_order']) {
    echo "You can edit order data".
} else {
    echo "Permission denied for ".$m['name'];
}
```
