This guide is designed to introduce Agile Data using analogies from Laravel. If you know Laravel well, you can contribute to this guide by making it more accurate.

**This article does not imply that Laravel or Agile Data is better. Both frameworks have a different design and excel at different things. Choose the one that suits you best.** 

## Architectural Differences

Laravel Model is designed is a super object, that implements a huge amount of functionality directly or by using traits. The Model also proxies calls into query builder which often implies that model will be connected with SQL database. 

Agile Model is designed to be lightweight and focus on accessing model data, actions and hooks. The database-related functionality is stored in "Persistence" class. Other functionality such as Joins, Relations and Expressions is implemented in separate classes and are "added" into the model as nested objects if required.

## ORM Implementation

Laravel Eloquent follow the basic implementation of ORM pattern but does provide a lot of enhancements on top. Agile Data differentiates itself from the ORM.

## Query Builder vs Model

Agile Data strictly separates "Business Model" and "Persistence model".

 - Agile Model can have primary table but can join more tables, so adding model record would populate multiple tables
 - Agile Model exist without the table.
 - Agile Model can source data from another Model.
 - Agile Model can be something much more abstract - such as random sequence generator




