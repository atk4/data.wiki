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

You can call load() several times and every time new data will be loaded for your model. If you used other frameworks, you can probably see that we're using different syntax to access data: `$m['name']` instead of `$m->name`. This method is chosen for the several reasons:

 - $m has some useful properties such as $m->table, $m->id, $m->data, and other internal properties.
 - your fields can contain characters that won't be recognized in a property, e.g. $m['first-name']

While we may be loosing some type-hinting magic by using dynamic fields, the model actually contains field types and other meta-information that can be useful in your application. `$m->getElement('can_edit_order')->type()` can tell your UI layer that this field is a boolean.

How is exactly Business Model loaded from Persistence Model? See [Explicit Loading and Saving](Explicit-Loading-and-Saving).