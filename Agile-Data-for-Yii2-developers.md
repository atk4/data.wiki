This guide is designed to introduce Agile Data to developers familiar with Yii2. 

**The purpose for this article is not to discredit Yii2, but rather highlight the differences in design, help you better understand the differences and decide for yourself which of the two is more suitable.**

THIS ARTICLE IS WORK IN PROGRESS. YOU ARE WELCOME TO MODIFY IT OR ADD BELOW.


Yii2 References:
 - http://www.yiiframework.com/doc-2.0/guide-start-databases.html

## Scope of functionality

Agile Data only focuses on data interaction and does not offer any functionality beyond that. It tries to be minimalistic and compact. No MVC or Config file handling. You can use Agile Data inside your Yii project easily, but not other way around.

## Agile Data models 

A model implementation in Agile Data is similar to Active Record in Yii although there are quite a few important differences. I'll start with similarities:

    // Yii2
    namespace app\models;
    use yii\db\ActiveRecord;
    class Country extends ActiveRecord { }

    $countries = Country::find()->orderBy('name')->all();

Agile Data is not very specific about namespaces, so you can use any. Also generally you would prefix your class with "Model_":
    
    // Agile Data
    namespace mydb;
    class Model_Country extends \atk4\data\Model { }

    $m = new Model_Country($db, 'country');
    $m->addFields(['name','code']);
    $countries = $m->setOrder('name')->export();

### Field Names

With Agile Data you should always remember that Model field "name" may not be `country.name` after all. Agile Data allow you to map business model fields into different ways to fetch and store the field:

    $m->addField('name', ['actual'=>'county_name']);
    $countries = $m->setOrder('name')->export();
    // [ ['id'=>1, 'name'=>'UK' ], .. ]

Even export() respects the mappings. Here is another example::

    $m->addFields(['code','short_name']);
    $m->addExpression('name', 'concat([code], " - ",  [short_name])');
    $countries = $m->setOrder('name')->export(['name']);
    // [ ['name'=>'UK' ], .. ]

    // Query: select `id`, contact(`code`, " - ", `short_name`) from country

### Active Query

Agile Data Models live in a "Business Universe" as explained above, however you can dip into the "Persistence" through "actions".

    $m = new Model_User($db);
    echo $count = $m->action('count')->getRow();  // how many users are there?

The action is a more generic concept, though and actions will work even if $db is not actually a SQL. The capabilities of the actions may differ. However as you most likely to use SQL anyway, you might want to learn about SQL Actions.

[http://dsql.readthedocs.io/en/develop/queries.html](DSQL Query Class) is used for SQL actions, which is very similar to db\Query. The query will be pre-configured with Model-related logic:

    $m = new Model_Client($db);
    $m->addCondition('is_vip', true);
    $m->join('country', ['prefix'=>'country'])->addFields(['name','code']);
    $m->hasMany('Order')->addField('total_orders',['aggregate'=>'sum','field'=>'amount']); 
    $m->addCondition('total_orders', '>', 1000);

    echo $count = $m->action('select')->getDebugQuery();  
    // gives you a SQL query with join and a few sub-selects

When you work with Agile Data, you are recommending to stay away from query building and always stay in "Business Model" mode.







Agile Data relies on two external libraries:

 - DSQL - A framework implementing Dynamic SQL builder.
 - Agile Core - A collection of framework traits such as hooks, containers and more.

## Connections vs Persistence

Agile Data uses Persistence instead of connections. Persistence does a heavy-lifting of picking out the data from inside your Model and storing it inside Database. There are several Persistence implementations:

 - SQL Persistence
 - Array Persistence
 - more can be added

Agile Models have very little knowledge of the capabilities of the database and can be used across multiple persistences without modification. 


## Business Model vs Persistence Model

Agile Data recognizes that $user['name'] may not always correspond to the "name" column in table "user". The physical column can be named differently, it can come from a different table, be a sub-select or expression. Agile Data implements column mapping, so when you write:

    $user->setOrder('name');

which column it will use depends on your persistence mapping.

## Statics, Class and Objects

Agile Data encourages you to create your own model classes, but you can use model even without a class:

    $user = new Model($db, 'user');
    $user->addField('name');
    $user->load(1);
    echo $user['name'];

Even when you define your model class, you can always add few more fields or conditions before using it.



 it will gradually build all the information and you can always add more fields, conditions, expressions at any time later in the code.

Agile Data has only one static method (Persistence::connect) and all the other methods must be called after you create the object.

## 





is a class that will take all the data from your Model and store it somewhere in exchange for an ID. You can then retrieve your data back. There are various types of Persistences:

 - SQL based
 - Array based
 - Various NoSQL vendors supported

Persistence makes very little assumptions about capabilities of the database.

## Model and Persistence

Capabilities of a Model 








## Agile Model

Agile Model is similar Eloquent model, but is much more lightweight as the basic functionality is distributed among other classes. Model can be used stand-alone or be associated with a Persistence. There are no globals in Agile Data, so you always need to pass dependencies




 - Builder - DSQL

Agile 

designed to be lightweight and focus on accessing model data, actions and hooks. The database-related functionality is stored in "Persistence" class. Other functionality such as Joins, Relations and Expressions is implemented in separate classes and are "added" into the model as nested objects if required.

## ORM Implementation

Laravel Eloquent follow the basic implementation of ORM pattern but does provide a lot of enhancements on top. Agile Data differentiates itself from the ORM.

## Query Builder vs Model

Agile Data strictly separates "Business Model" and "Persistence model".

 - Agile Model can have primary table but can join more tables, so adding model record would populate multiple tables
 - Agile Model exist without the table.
 - Agile Model can source data from another Model.
 - Agile Model can be something much more abstract - such as random sequence generator



