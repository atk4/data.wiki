This document describes a concept for a new Data Access Layer design. 

## Our design goals are:

 - Design around existing challenges in ORM, ActiveRecord and SQL Builders.
 - Come up with a clean concept before coding.
 - Implementation must be simple for new developers and powerful enough for seasoned geeks.
 - Educate developers on efficient database use instead of resorting to "hacks" (pre-fetching etc).
 - Any Query. Should be usable with any database schema and produce any request.
 - PDO/SQL Vendor support as well as NoSQL vendor support.
 - Take full advantage of Vendor features where possible (sub-queries, derived query, expressions)
 - Never execute hidden queries.
 - Keep low overheads. Small code footprint.
 - Allow to fully separate "Business Models" from "Persistence logic".
 - Provide reliable way to Unit-test Business Logic and all operations without need of default database.
 - Minimum requirements, PHP 5.5+.
 - Full unit test coverage, standard compliance, detailed documentation.
 - License under MIT.


# Intro: Reinventing the faulty ORM concept. (+sub-queries, joins, data-sets, events, active record and n+1 problem) 
as posted https://www.reddit.com/r/PHP/comments/4f2epw/reinventing_the_faulty_orm_concept_subqueries/
