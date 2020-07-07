### What Is Data Modeling?

A data model is a conceptual representation of a business requirement (logical data model) or a database objects (physical) required for a database. The approach by which data models are created is called as data modeling.

*Data modelling is the process of creating a model for the data to store in a database. It is a conceptual representation of data objects, the association between different data objects and the rules

### What Does Data Model Contain?

* **Logical Data Model**: Entity, Attributes, Super Type, Sub Type, Primary Key, Alternate Key, Inversion Key Entry, Rule, Relationship, Definition, business rule, etc
* **Physical Data Model**: Table, Column, Primary key Constraint, Unique Constraint or Unique Index, Non Unique Index, Check Constraint, Default Value, Foreign Key, comment etc.

### What is a Logical Data Model?

A logical data model is the version of a data model that represents the business requirements (entire or part of an organization). This is the actual implementation and extension of a conceptual data model. Logical Data Models contain Entity, Attributes, Super Type, Sub Type, Primary Key, Alternate Key, Inversion Key Entry, Rule, Relationship, Definition etc. The approach by which logical data models are created is called as logical data modeling.

### What Is A Physical Data Model And Physical Data Modeling?

When a data modeler works with the client, his title may be a logical data modeler or a physical data modeler or combination of both. A logical data modeler designs the data model to suit business requirements, creates and maintains the lookup data, compares the versions of data model, maintains change log, generate reports from data model and whereas a physical data modeler has to know about the source and target databases properties.

A physical data modeler should know the technical-know-how to create data models from existing databases and to tune the data models with referential integrity, alternate keys, indexes and how to match indexes to SQL code. It  would be good if the physical data modeler knows about replication, clustering and so on.

### What is a Table (entity)?

A table is a entity which stores records of the same type. Each record is a row in the table and can contain many attributes, which are the columns

### What is a Column (attribute)?

A column is a vertical alighment of the data and contains related information to that column.

### What is a Row?

Is an horizontal alignment of the data

### What is Entity Relationship Diagram (ERD)?

??

### Explain various types of data models

There are mainly three different types of data models:

**Conceptual**: Conceptual data model defines what should the system contain. This model is typically created by business stakeholders and data architects. The purpose is to organize, scope, and define business concepts and rules.

**Logical**: Defines how the system should be implemented regardless of the DBMS. This model is typically created by data architects and business analysts. The purpose is to develop a technical map of rules and data structures.

**Physical**: This data model describes how the system will be implemented using a specific DBMS system. This model is typically created by DBA and developers. The purpose is the actual implementation of the database.

### Explain fact and fact table

The fact represents quantitative data. For example, the net amount which is due. A fact table contains numerical data as well as foreign keys from dimensional tables.

### Explain dimension and attribute

Dimensions represent qualitative data. For example, product, class, plan, etc. A dimension table has textual or descriptive attributes. For example, the product category and product name are two attributes of the product dimension table.

### List out various design schema in data modelling

There are two different types of data modelling schema: 
* Star Schema
* Snowflake Schema

### When should you consider denormalization?

??

### What is the fact less fact?

Fact less fact is a table having no fact measurement. It contains only the dimension keys.

### What is in-memory analytics?

In-memory analytics is a process of caching the database in RAM.

### Define data sparsity?

Data sparsity is a term used for how much data you have for entity/ dimension of the model.

### What is composite primary key?

Composite primary key is referred to the case where more than one table column is used as a part of primary key.

### What is primary key?

Primary key is a column or group of columns that unequally identify each and every row in the table. The value of primary key must not be null. Every table must contain one primary key.

### Explain foreign key

Foreign key is a group of attributes which are used to link parent and child table. The value of the foreign key column, which is available in the child table, is referred to the value of the primary key in the parent table.

### What is metadata?

Metadata describes the data about data. It shows what type of data is actually stored in the database system.

### What is datamart?

A data mart is a condensed version of a data warehouse and is designed for use by a specific department, unit, or set of users in an organization. E.g., marketing sales, HR, or finance.

### What are the examples of the OLTP system?

* Sending a text message
* Add a book to shopping cart
* Online airline ticket booking
* Online banking
* Order entry

### What is check constraint?

Check constraint is used to verify a range of values in a column.

### List out the types of normalization?

Types of normalizations are: 
* First normal form
* Second normal form
* Third normal forms
* Boyce-codd fourth
* Fifth normal forms

### What is forward data engineering?

Forward engineering is a technical term used to describe the process of translating a logical model into a physical implement automatically.

###  What is PDAP?

It is a data cube that stores data as a summary. It helps the user to analyse data quickly. The data in PDAP is stored in a way that reporting can be done with ease.

### Explain snow flake schema database design

A snowflake schema is an arrangement of a dimension table and fact table. Generally, both tables are further broken down into more dimension tables.

### Explain analysis service

Analysis service gives a combined view of the data that is used in data mining or OLAP.

### What is sequence clustering algorithm?

Sequence clustering algorithm collects paths which are similar or related to each other and sequences of data having events.

### What is discrete and continuous data?

Discreet data is a finite data or defined data. E.g., gender, telephone numbers. Continuous data is data that changes in a continuous and ordered manner. E.g., age.

### What is the time series algorithm?

Time series algorithm is a method to predict continuous values of data in table. E.g., Performance one employee can forecast the profit or influence.

### What is Business Intelligence?

BI (Business Intelligence) is a set of processes, architectures, and technologies that convert raw data into meaningful information that drives profitable business actions. It is a suite of software and services to transform data into actionable intelligence and knowledge.

### What is bit mapped index?

Bitmap indexes are a special type of database index that uses bitmaps (bit arrays) to answer queries by executing bitwise operations.

### Explain data warehousing in detail

Data warehousing is a process for collecting and managing data from varied sources. It provides meaningful business enterprise insights. Data warehousing is typically used to connect and analyse data from heterogeneous sources. It is the core of the BI system, which is built for data analysis and reporting.

### What is junk dimension?

Junk dimension combines two or more related cardinality into one dimension. It is usually Boolean or flag values.

### Explain data collection frequency

Data collection frequency is the rate to collect the data. It also passes through various stages. These stages are: 

* Extracting from various sources
* Transforming
* Cleansing
* Storing.

### What is database cardinality?

Cardinality is a numerical attribute of the relationship between two entities or entity sets.

### What are the different types of cardinal relationships?

Different types of key cardinal relationships are:

* One-to-One Relationships
* One-to-Many Relationships
* Many-to-One Relationships
* Many-to-Many Relationships

### Define Critical Success Factor and list its four types:

Four types of critical success factor are:

* Industry CSFs
* Strategy CSFs
* Environmental CSFs
* Temporal CSFs

### What is the difference between Star schema and Snowflake schema?

TODO: There is a nice table about this topic in  https://www.guru99.com/data-modeling-interview-questions-answers.html

### What is identifying relationship?

Identifying entity relationships in DBMS is used to identify a relationship between two entities: 1) strong entity, and 2) weak entity.

### What is a self-recursive relationship?

Recursive relationship is a standalone column in a table which is connected to the primary key of the same table.

### Explain relational data modelling

Relational data modelling is representation of objects in a relational database, which is usually normalized.

### What is predictive modelling analytics?

The process of validating or testing a model which would used to predict testing and validating outcomes. It can be used for machine learning, artificial intelligence, as well as statistics.

### What is the difference between logical data model and physical data model?

?? Check guru99

### What are the different types of constraints?

Some of the different types of constraints could be: unique, null values, foreign keys, composite key or check constraint, etc.

### Explain the process-driven approach of data modelling

Process-driven approach used in data modelling follows a step by step method on the relationship between the entity-relationship model and organizational process

### What are the advantages of using data modelling?

The advantages of using data modelling in data warehousing are:

* It helps you to manage business data by normalizing it and defining its attributes.
* Data modelling integrates the data of various systems to reduce data redundancy.
* It enables to create efficient database design.
* Data modelling helps the organization department to function as a team.
* It facilitates to access data with ease. 

### What are the disadvantages of using data modelling?

The disadvantages of using data modelling are:

* It has less structural independency
* It can make the system complex.

### What is index?

Index is used for a column or group of columns to retrieve data fast.

### What are the characteristics of a logical data model?

Characteristics of logical data model are:

* Describes data needs for a single project but could integrate with other logical data models based on the scope of the project.
* Designed and developed independently from the DBMS.
* Data attributes will have datatypes with exact precisions and length.
* Normalization processes to the model, which is generally are applied typically till 3NF.

### What are the characteristics of physical data model?

Characteristics of physical data model are:

* The physical data model describes data need for a single project or application. It may be integrated with other physical data models based on project scope.
* Data model contains relationships between tables that address cardinality and nullability of the relationships.
* Developed for a specific version of a DBMS, location, data storage, or technology to be used in the project.
* Columns should have exact datatypes, lengths assigned, and default values.
* Primary and foreign keys, views, indexes, access profiles, and authorizations, etc. are defined

### What are the two types of data modelling techniques?

Two types of data modelling techniques are: 
* Entity-relationship (E-R) Model
* UML (Unified Modelling Language).

### What is UML?

UML (Unified Modelling Language) is a general-purpose, database development, modelling language in the field of software engineering. The main intention is to provide a generalized way to visualize system design.

### Explain object-oriented database model

The object-oriented database model is a collection of objects. These objects can have associated features as well as methods.

### What is a network model?

It is a model which is built on hierarchical model. It allows more than one relationship to link records, which indicates that it has multiple records. It is possible to construct a set of parent records and child records. Each record can belong to multiple sets that enable you to perform complex table relationships.

### What is hashing?

Hashing is a technique which is used to search all the index value and retrieve desired data. It helps to calculate the direct location of data, which are recorded on disk without using the structure of the index.

### What is business or natural keys?

Business or Natural keys is a field that uniquely identifies an entity. For example, client ID, employee number, email etc.

### What is compound key?

When more than one field is used to represent a key, it is referred to as compound key

### What is the difference between primary key and foreign key?

[TODO] Copy table from guru


### What is first normal form?

First normal form or 1NF is a property of a relation available in relational database management system. Any relation is called first normal form if the domain of every attribute contains values which are atomic. It contains one value from that domain.

### What are the requirements of the second normal form?

The requirements of second normal form are:

* It should be in first normal form
* It does not contain any non-prime attribute, which is functionally dependent on any subset of candidate key of the table relation

### What are the requirements of the second normal form?

The requirements of second normal form are:

* It should be in first normal form.
* It does not contain any non-prime attribute, which is functionally dependent on any subset of candidate key of the table relation.

### What are the rules for third normal form?

Rules for third normal forms are:

* It should be in second normal form
* It has no transitive functional dependencies.

### What is fourth normal form in DBMS?

Fourth normal form is a level of database normalization where there must not have non trivial dependency other than candidate key

### What is the rule of the fifth normal form?

A table is in 5th normal form only if it is in 4th normal form, and it cannot be decomposed into any number of smaller tables without loss of data.

### What is the importance of using keys?

* Keys help you to identify any row of data in a table. In a real-world application, a table could contain thousands of records.
* Keys ensure that you can uniquely identify a table record despite these challenges.
* Allows you to establish a relationship between and identify the relation between tables
* Help you to enforce identity and integrity in the relationship.

### What is a Surrogate Key?

An artificial key which aims to uniquely identify each record is called a surrogate key. These kinds of key are unique because they are created when you don't have any natural primary key. They do not lend any meaning to the data in the table. Surrogate key is usually an integer.

### Explain alternate key in detail

Alternate key is a column or group of columns in a table that uniquely identifies every row in that table. A table can have multiple choices for a primary key, but only one can be set as the primary key. All the keys which are not primary key are called an Alternate Key.


### What is a database management system?

Database management system or DBMS is a software for storing and retrieving user data. It consists of a group of programs which manipulate the database.

### What is normalization?

Normalization is a database design technique that organizes tables in a manner that reduces redundancy and dependency of data. It divides larger tables into smaller tables and links them using relationships.

### Explain the characteristics of a database management system

* Provides security and removes redundancy
* Self-describing nature of database system
* Insulation between programs and data abstraction
* Support of multiple views of data.
* Sharing of data and multiuser transaction processing
* DBMS allows entities and relations among them to form tables.
* It follows the ACID concept (Atomicity, Consistency, Isolation, and Durability).
* DBMS supports a multi-user environment that allows users to access and access and manipulate data in parallel.

### Explain the concept of RDBMS

Relational Database Management System is a software which is used to store data in the form of tables. In this kind of system, data is managed and stored in rows and columns, which is known as tuples and attributes. RDBMS is a powerful data management system and is widely used across the world.

### What are the advantages of data model?

Advantages of the data model are:

* The main goal of a designing data model is to make sure that data objects offered by the functional team are represented accurately.
* The data model should be detailed enough to be used for building the physical database.
* The information in the data model can be used for defining the relationship between tables, primary and foreign keys, and stored procedures.
* Data Model helps businesses to communicate within and across organizations.
* Data model helps to documents data mappings in the ETL process
* Help to recognize correct sources of data to populate the model


### What are the disadvantages of Data Model?

Disadvantages of Data model are:

* To develop Data model, one should know physical data stored characteristics.
* This is a navigational system that produces complex application development, management. Thus, it requires knowledge of the biographical truth.
* Even smaller changes made in structure require modification in the entire application.
* There is no set of data manipulation language in DBMS.

### Explain various types of fact tables

There are three types of fact tables:

* **Additive**: It is a measure that is added to any dimension.
* **Non-additive**: It is a measure that can't be added to any dimension.
* **Semi-additive**: It is a measure that can be added to a few dimensions.

### What is aggregate table?

The aggregate table contains aggregated data that can be calculated using functions such as"

* Average
* Max
* Min
* Count
* Sum

### What is Confirmed dimension

A conformed dimension is a dimension which is designed in a way that can be used across many fact tables in various areas of a data warehouse.

### List types of Hierarchies in data modelling

There are two types of Hierarchies: 
* Level based hierarchies 
* Parent-child hierarchies

### What is the difference between a data mart and data warehouse?

Image from guru

### What is XMLA?

XMLA is an XML analysis that is considered as standard for accessing data in Online Analytical Processing (OLAP).

### Explain junk dimension

Junk dimension helps to store data. It is used when data is not proper to store in schema.

### Explain chained data replication

The situation when a secondary node selects target using ping time or when the closest node is a secondary, it is called as chained data replication

### Explain Virtual Data Warehousing

A virtual data warehouse gives a collective view of the completed data. A virtual data warehouse does not have historical data. It is considered as a logical data model having metadata.

### Explain snapshot of data warehouse

Snapshot is a complete visualization of data at the time when data extraction process begins.

### What is a bi-directional extract?

The ability of system to extract, cleanse, and transfer data in two directions is called as a directional extract.

