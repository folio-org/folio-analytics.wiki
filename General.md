# General

In this cookbook you will find general introductions to how to query data from Metadb using SQL.

## Table of Contents

- [1\. FOLIO system layers](#1-folio-system-layers)
- [2\. What is Metadb?](#3-what-is-metadb)
- [3\. Types of tables in the database from Metadb](#4-types-of-tables-in-metadb)
    - [3.1\. Derived tables](#31-derived-tables)
    - [3.2\. Extracted tables](#32-extracted-tables)
        - [3.2.1\. Main tables](#321-main-tables)
        - [3.2.2\. Current tables](#322-current-tables)
        - [3.2.3\. Main transformed tables](#323-main-transformed-tables)
        - [3.2.4\. Current transformed tables](#324-current-transformed-tables)
- [4\. Extract data from JSON objects](#5-extract-data-from-json-objects)
- [5\. Using the extracted tables in Metadb](#6-using-the-extracted-tables-in-metadb)
- [6\. Using CTE to prepare data to use them in queries](#7-using-cte-to-prepare-data-to-use-them-in-queries)
- [7\. Sample queries](#8-sample-queries)
- [8\. Cookbooks](#9-cookbooks)

1\. FOLIO system layers
--------------------
FOLIO has multiple system layers.

|Layer       |
|------------|
|UI Toolkit  |
|Apps        |
|OKAPI       |
|System Layer|

The system layer is interesting for querying data via SQL directly from the FOLIO database. The actual FOLIO database is located in this layer. The other layers above provide interfaces to interact with applications. Metadb uses the OKAPI layer to communicate with the FOLIO system.


[[top](#general)]

2\. What is Metadb?
--------------------
Software that creates and update a Postgres database with data from FOLIO. It is an automated data flow through the messaging service Kafka (OKAPI layer), which means Metadb has live data. A transformation is carried out that makes the data relationally available and creates different types of tables. 

Documentation: https://metadb.dev/doc/


[[top](#general)]

3\. Types of tables in the database from Metadb
--------------------

3.1\. Derived tables
--------------------
These kind of tables are created by the community and located in the Folio Analytics repository. The SQL statements to create the derived tables are downloaded from the repository and executed by Metadb. 
Derived tables behave similarly to materialized views. That means, separate tables are created that merge data from different tables and provide it as a single table. This reduces the complexity of queries and can improve performance.


[[top](#general)]

3.2\. Extracted tables
--------------------
Metadb creates an own database which contains the data from the FOLIO database. To get the data, Metadb use the Kafka messaging system. After Metadb received the data, a transformation process begin and creates different kind of "extracted tables".

3.2.1\. Main tables
--------------------
Tables with two underscores at the end of the name.

Example: `patrongroup__`

These tables contain the current data sets and the history of all previous states (historical data).


[[top](#general)]

3.2.2\. Current tables
--------------------
Tables without two underscores at the end of the name.

Example: `patrongroup`

These tables only contain the current records.


[[top](#general)]

3.2.3\. Main transformed tables
--------------------
Tables with 2 underscores and a t and two underscores at the end.

Example: `patrongroup__t__`

Metadb generates transformed tables to make certain attributes relationally searchable, such as JSON objects. These tables here are similar to the main tables, only they are transformed.


[[top](#general)]

3.2.4\. Current transformed tables
--------------------
Tables with 2 underscores and a t at the end.

Example: `patrongroup__t`

These are like the main transformed tables, but only contain the current data records.


[[top](#general)]

4\. Extract data from JSON objects
--------------------


[[top](#general)]

5\. Using the extracted tables in Metadb
--------------------


[[top](#general)]

6\. Using CTE to prepare data to use them in queries
--------------------


[[top](#general)]

7\. Sample queries
--------------------


[[top](#general)]

8\. Cookbooks
--------------------


[[top](#general)]