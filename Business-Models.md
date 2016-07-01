Some relevant points from the philosophy section:
* Business logic should be database-agnostic
* Persistence should be declarative
* Impedance Mismatch

A good application separates code into 3 piles:

 1. business logic
 2. persistence (business logic talking with database)
 3. presentation (business logic talking with user)

Agile Data provides you with a framework to follow in #1 and #2.

## Design Business Logic first

Your business logic is object-oriented. Forget about database and tables and think in terms of logical entities. Here is my example:

 - Company
 - User
 - Invoice
   - Sales Invoice
   - Purchase Invoice
 - Payment
   - Payment In
   - Payment Out
 - Contact
   - Client
   - Supplier
 - Address

I make use of inheritance to avoid code duplication and I'm following my business needs very closely. I'm using Agile principles to get the basic code done.

```
class Model_User extends \atk4\data\Model
{
    public $table = 'user';
    function init()
    {
        parent::init();

        $this->addFields(['name', 'surname', 'email']);
    }
}

class Model_Company extends \atk4\data\Model
{
    public $table = 'company';
    function init()
    {
        parent::init();

        $this->addField('name');
    }
}
```

Documentation Links:
 - $table - declares desired name of the main table / collection when persisting
 - addField(), addFields() - define regular fields

### Model Extending and Conditioning

In my case, some models will work with a more specific type of records. Let's describe "Contact" and "Client":

```
class Model_Contact extends \atk4\data\Model
{
    public $table = 'contact';
    function init()
    {
        parent::init();

        $this->addField('name');
        $this->addField('type', ['enum'=>['client','supplier']]);
    }
}
class Model_Client extends Model_Contact
{
    function init()
    {
        parent::init();
        $this->addCondition('type', 'client');
    }
}
```

Documentation:
 - addCondition(); - restrict scope of the model by enforcing conditions

### Relationships

Describe the relationship between various models of our logic:

```
add to Model_User::init()

    $this->hasMany('Companies', ['Model_Company', 'their_field'=>'owner_user_id']);

add to Model_Company::init();

    $this->hasOne('owner_user_id', 'Model_User');
```

Documentation:
 - hasMany()
 - hasOne()

### Joined Tables

To avoid duplication in our database, we see that Invoice and Payment documents contain a lot in common. We have made a decision to properly arrange that inside database as well as in code:

```
abstract class Model_Document extends atk4\data\Model 
{
    public $table = 'document';
    function init()
    {
        parent::init();

        $this->addFields(['ref_no', 'doc_date']);

        $this->addField('from_contact_id', ['system'=>true]);
        $this->addField('to_contact_id', ['system'=>true]);
    }
}

class Model_Invoice extends Model_Document
{
    function init()
    {
        parent::init();
        $inv = $this->join('invoice.document_id');
        $inv->addFields(['total_gross', 'total_net', 'total_vat']);
    }
}

class Model_Invoice_Sale extends Model_Invoice
{
    function init()
    {
        parent::init();
        $this->hasOne('client', 


        $inv->addFields(['total_gross', 'total_net', 'total_vat']);
    }

}
```





Your application however would have different functionality for those 2 types of users: "Client" and "Admin". Forgetting your database structure and focusing only on your Domain Model, let's design two new classes:

```
class Model_Client extends Model_User
{
    function init() {
        parent::init();

        $this->addCondition('type', 'client');

        $this->hasMany('Order');
        $this->hasMany('Order_Completed');

        $this->addExpression('completed_orders')
            ->set($this->ref('Order_Completed')->count());
    }
}

class Model_Admin extends Model_User
{
    function init() {
        parent::init();

        $this->addCondition('type', 'admin');

        $this->addField('can_edit_users')->type('boolean');
        $this->addField('can_edit_orders')->type('boolean');
    }
}
```

We love OOP, so we extend "Model_User" to create business models for Client and Admin. We have defined conditions for children-classes that use "type" to restrict access to records. This way when you try to access "Admin" record, you won't be able to accidentally load or save "Client" record despite them physically being in same table (or collection).

If you could imagine all the possible records that "Model_User" model can access - that is it's "DataSet". Since we defined some condition to "Model_Client" it will be able to operate only with a sub-set of that data. In other words - regardless of what you do with "Model_Client" you won't be able to create a record that can be loaded by "Model_Admin". This is done for data safety in your application.

But we do more things to those child models - they gain some unique traits. For example "Model_Client" uses [relation mapping](Relation-Mapping) to define relation with Model_Order and Model_Order_Completed. You may have guessed that Model_Order_Completed is likely a sub-set of Model_Order, but we view them as a very different entities.

Next we are adding [expression](Expressions) called "completed_orders". This is like a formula in Excel that would define a new column for each Client containing number of completed order. The important bit here is that we are only thinking in "Domain Model". 

What about Model_Admin? It has gained 2 new fields that define admin permissions. Clearly those fields are not needed for Client.

Next you probably want to learn how you can access some data. We are using a variant of [active record](Active-Record) pattern.