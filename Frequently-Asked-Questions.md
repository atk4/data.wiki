## Why don't you use "X" ORM or "Y" Query Builder?

There are many good libraries designed to simplify your work with the databases, but in our opinion they focus on a single pattern too much, without giving developer enough diversity to make their own decision on how to work with the database. As a result the results are sub-optimal.

## Why can't you contribute to "X" ORM or "Y" Query Builder?

Once library/framework is released and stable it must remain consistent through the releases or it will break production code for developers who rely on it. It is also easier for us to create a new library from scratch then try and fix something that is designed to work differently.

## Are you starting to write code from scratch?

No. We will use DSQL library (which we wrote ourselves too) for building SQL queries. We are also looking to reuse some goodies from Agile Toolkit Model code ([1](https://github.com/atk4/atk4/blob/develop/lib/Model.php), [2](https://github.com/atk4/atk4/blob/develop/lib/SQL), [3], (https://github.com/atk4/atk4/tree/develop/lib/Controller/Data) [Documentation]( http://book.agiletoolkit.org/model.html))


