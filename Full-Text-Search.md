## Full Text Search

Starting with version 4.0.0, Babelfish provides limited support for Full Text Search (FTS). FTS is a powerful feature in relational databases that enables efficient searching and indexing of text-heavy data. It allows users to perform complex text searches and retrieve relevant results quickly. FTS is particularly valuable for applications that deal with large volumes of textual data, such as content management systems, e-commerce platforms, and document archives.

## Overview of Supporting Features for Full-text Search

* `CONTAINS` clause Support:
    * Comprehensive handling and translation of `simple_term` search strings.
    * Basic support for the `CONTAINS` clause. 

```
 CONTAINS (   
     {   
        column_name
     }   
     , '<contains_search_condition>'
 )
```

> [!NOTE]  
> _Currently, only English language is supported._



* `FULLTEXT INDEX` clause Support:
    * Supports only CREATE FULLTEXT INDEX ON table_name(column_name [...n]) KEY INDEX index_name statement.
    * Supports full DROP FULLTEXT INDEX statement..

## Unsupported features in Babelfish for Full Text Search

* Currently, the following options aren't supported in Babelfish for `CONTAINS` Clause.
    * Multiple columns like `column_list`
    * PROPERTY attribute
    * `prefix_term`, `generation_term`, `generic_proximity_term`, `custom_proximity_term`, and `weighted_term`
    * Boolean operators
    * Special characters and Languages other than English aren't supported. You will receive the generic error message for unsupported characters and language

      `Full-text search conditions with special characters or languages other than English are not currently supported in Babelfish`


* Currently, the following options aren't supported in Babelfish for `CREATE FULLTEXT INDEX` Clause.
    * [ TYPE COLUMN type_column_name ]
    * [ LANGUAGE language_term ]
    * [ STATISTICAL_SEMANTICS ]
    * catalog filegroup options
    * with options
* Creating a full text catalog isn't supported. Creating a full text index doesn't require a full text catalog.

