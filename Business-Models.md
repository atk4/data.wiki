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

    $this->hasMany(
        'Companies', 
        ['Model_Company', 'their_field'=>'owner_user_id']
    );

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
        $this->addField(
            'doc_type',
            ['enum'=>['invoice','payment']]
        );

        $this->addFields([
            ['from_contact_id', 'system'=>true],
            ['to_contact_id', 'system'=>true]
        ]);
    }
}
```

In my code above I have used different ways to define fields. You can pick the format that you like best or that is more suitable for your current case.

I have declared Model_Document as abstract and it won't be used on it's own. It is a useful object to extend when I'll be defining Model_Invoice and Model_Payment.

The field 'doc_type' is provisioned to help me remember the type of a used document.

Here I have also defined two system fields

Documentation:

 - Field types, enums
 - Field flags, system


```
class Model_Invoice extends Model_Document
{
    function init()
    {
        parent::init();
        $this->addCondition('doc_type', 'invoice');
        $inv = $this->join('invoice.document_id');
        $inv->addFields(['total_net', 'total_vat']);
        
        $this->addExpression('total_gross', '[total_net]+[total_vat]');
    }
}
```


Invoice essentialy is an extension ot the Document, but it needs to store more fields, such as 'total_net' and 'total_vat'. Those fields are declared in a separate table 'invoice' that has a foreign key 'document_id'.

Defining a strong join here will make sure records in both tables are added simultaniosly and ID's are linked up automatically. Joining table returns a object of type 'Join' that can be used to define more fields that will be stored inside 'invoice' table. 

I have also added an Expression - which is a read-only field that is calculated inside the database. 

Documenattion:
 - Join
 - Expression


### Expressions defined through relatios

Relations describe how two independent models relate to each-other but in conjunction with Expressions they can pull and consolidate data from related entries for you. This is always done in the database - meaning the Queries will be modified as required:

 
```
class Model_Invoice_Sale extends Model_Invoice
{
    function init()
    {
        parent::init();
        $rel = $this->hasOne(
            'client',
            ['Model_Client', 'our_field'=>'from_contact_id']
        );
        $rel->addFields(['contact'=>'name']);

    }

}
```

I am linking Invoice_Sale with Client here (and not on the deeper level) because this is a logical relation and this is how my application will operate.

Calling hasOne() returns a special relation object that can be used for "importing" certain fields from Client and defines them as Expression in my invoice. In this case I'm defining 'contact' expression that will feature a sub-select fetch of clent's name.

I also want my "Client" model to have relationship to Invoices:


```
add to Model_Client::init()

    $inv = $this->hasMany(
        'Invoices',
        ['Model_Invoice_Sale', 'their_field'=>'from_contact_id']
    );
    $inv->addField(
        'total_sales', 
        ['aggregate'=>'sum', 'field'=>'total_gross']
    );
```

Here I have defined one-to-many relationship and then declared aggregate expression. The 'total_sales' of a client will be expressed as a sub-select that sums up 'total_gross' amounts of all the invocies, that belong to a corresponding client.

I must note that Expressions are composable - they can rely on other expressions and they behave as a regular fields with exception that you cannot modify them.


