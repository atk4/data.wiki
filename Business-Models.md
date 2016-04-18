When you design application, there are "business models" and "tables in SQL". A more correct terms that are used in industry are "Domain Model" and "Persistence Model". 

The reality is that often those two are [designed differently](https://en.wikipedia.org/wiki/Object-relational_impedance_mismatch). If you try to use your "tables" as your "Domain Model", your application logic starts to rely on your database too much. Next time you change a field you will have to rewrite half of your application because of that.

A conclusion is that [DM] and [PM] are independent. Luckily we came up with a great way how you can design your business logic and link it with your tables.

## Always think about Business Models first

Create a new model that represents person, or business entity. In my example I'll use "User". 

```
class Model_User extends \atk4\data\Model
{
    private $table = 'user';
    function init() {
        parent::init();

        $this->addField('name');
        $this->addField('surname');
        $this->addField('email');

        $this->addField('type')->enum(['client', 'admin']);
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