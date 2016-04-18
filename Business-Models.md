When you design application, there are "business models" and "tables in SQL". A more correct terms that are used in industry are "Domain Model" and "Persistence Model". 

The reality is that often those two are [designed differently](https://en.wikipedia.org/wiki/Object-relational_impedance_mismatch). If you try to use your "tables" as your "Domain Model", your application logic starts to rely on your database too much. Next time you change a field you will have to rewrite half of your application because of that.

A conclusion is that [DM] and [PM] are independent. Luckily we came up with a great way how you can design your business logic and link it with your tables.

## Always think about Business Models first

Create a new model that represents person, or business entity. In my example I'll use "Person". 

```
class Model_Person extends \atk4\data\Model
{
    function init() {
        parent::init();

        $this->addField('name');
        $this->addField('surname');
        $this->addField('email');
    }
}
```



