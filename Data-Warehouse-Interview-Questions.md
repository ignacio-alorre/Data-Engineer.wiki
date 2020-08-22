### Define Data Warehousing in simple words

Data warehousing can be called a repository of data, which helps management teams in driving apt business decisions.

### Are a database and data warehousing the same thing?

The database is a way of storing information in an organized format, and it is represented in the form of a table, columns, and rows. Nowadays, companies use dedicated database management software (DBMS) to store crucial data.

While data warehousing also helps in storing data, it is used to store a large chunk of data, and it allows users to use data for complex queries. For this, users take the help of Online Analytical Processing (OLAP).

Though both database and data warehouses are relational data systems, they serve different purposes. Below are some key differences:

img

### How is OLTP different from OLAP?

OLTP stands for Online Transactional Processing, which deals with current data and is characterized by short write transactions. The main objective of OLTP is to record all the current update, insertion, and deletion, and thus, it is less time consuming and easy to maintain. Also, OLTP acts as a source of data for OLAP.

The focus of OLAP is to store historical data that has been processed by OLTP. OLAP helps in data analysis and support in reaching out to meaningful interpretations. Some of the noticeable difference between OLTP and OLAP are:

img

### What are some benefits of cloud-based data warehouses when compared to on-premise solutions?

In the last few years, cloud computing is prevalent, and now most of the companies prefer to use cloud-based data warehouses over traditionally used on-site warehouses. Below are the top reasons for companies using cloud-based data warehouses:

* It is easy and practical to scale data warehouse in the cloud.
* It is economical to store data warehouse on the cloud as it eliminates the hardware and licensing cost, which is required for on-site warehouse setup.
* The cloud data warehouse is optimized for data analytics because it uses Massively Parallel Processing (MPP) and columnar storage, which are known for offering better performance and helps in executing complex queries.

### Name essential approaches to data warehouse design

Inmon approach or top-down was proposed by Mr. Bill Inmon, the Father of data warehousing. In this approach, first, it is recommended to prepare a data warehouse, and then Data Marts are created. Through this strategy, the data warehouse becomes the central point of Corporate Information Factory (CIF), which acts as a logical framework for BI.

Kimball approach, also known as a bottom-up approach, suggests creating Data Mart first and later integrating it to a more massive data warehouse to complete a data warehouse. This integration of Data Mart is known as a data warehouse bus (BUS) architecture.

### What are the advantages and disadvantages of the Inmon approach?

Below are some advantages and disadvantages of top-down or Inmon design:

img

### What are the advantages and disadvantages of the Kimball approach?

Below are some advantages and disadvantages of bottom-up or Kimball design:

img

### Which are the different types of data warehousing?

There are three types of data warehousing:

**<u>Enterprise Data Warehouse</u>**<br>
It merges organizational data from its different functional areas in a centralized manner. It helps with data extracting and transforming and offers a detailed overview of any particular object in the data model.

**<u>Operational Data Store</u>**<br>
It gives an option to produce the date from the database instantly and supports business operations by integrating contrast data from multiple sources.

**<u>Data Mart</u>**<br>
Data Mart stores data from a particular functional area, and it comprises a subset of data that is saved in the data warehouse. It helps the analyst in swiftly analyzing the data by shrinking the volume of a large chunk of data.

### Name 3 types of Data Mart

Below are the 3 different types of Data Marts:

* **Dependent**: It sources organizational data from a single data warehouse and helps in developing more Data Marts.
* **Independent**: Here, no data is dependent on central or enterprise data warehouse, and data can be used separately for conducting an independent analysis.
* **Hybrid**: It helps in ad hoc integration and is used when a data warehouse comprises inputs from different sources.

**Sources**

* https://learning.naukri.com/articles/data-warehouse-interview-questions-and-answers/

### What is data warehouse architecture?

Conceptualized with a relational database management system (RDBMS), data warehouse architecture serves as a central repository for informational data. Here, the central repository includes several key components that make the environment operative, compliant, and accessible to operational systems.

### What is the three-tier architecture of a data warehouse?

Below is the three-tier data warehouse architecture:

img

1- Bottom Tier<br>
It represents the data warehouse database server, which is also known as the relational database system. It uses backend tools and utilities that are used to feed data and perform functions like – Extract, Clean, Load, and Refresh.

2- Middle Tier<br>
It represents the OLAP Server, which is a form of extended relational database management system. It is known to implement multidimensional data and operations.

3- Top Tier<br>
It factors the front-end client layer and holds query, analysis, and data mining tools.

### What are the different stages of data warehouse decision support evolution?

Below are the 5 stages involved in data warehouse decision support evolution:

* Report
* Analyze
* Predict
* Operationalize
* Active warehousing

### Name the components of data warehousing.

Below are the 5 components of data warehousing:

* Data Warehouse Database
* Sourcing, Acquisition, Clean-up and Transformation Tools (ETL)
* Metadata
* Query Tools
* Data warehouse Bus Architecture

### State something about real-time data warehousing

Real-time data warehousing is a concept, which reflects the real-time state of the warehouse by capturing the data as soon as it occurs. It has low latency data, which is fast, scalable, and simple to use.

### What are the benefits of real-time data warehousing?

Below are some benefits of using real-time data warehousing:

* Eases decision making
* Resolves the problem of ideal data load
* Ensures quick recovery and permits more rapid interventions
* Eliminates batch window
* Easy to optimize by running transformations in the database

### What should you avoid when planning to construct a real-time data warehouse?

One must avoid mistakes like:

* Not focusing on data integrity when constructing real-time data
* Overlooking traditional OLTP systems
* Not initiating business process changes in real-time data warehousing

### What do you mean by SCD?

SCD stands for a slowly changing dimension, which is used to store and manage historical data. It is among the most critical tasks that support tracking dimension record history.

### Which are the three types of SCD?

Below are the three types of slowly changing dimension:

* SCD 1 – Overwriting current record with the new record
* SCD 2 – Creating another dimension record to an existing customer dimension table
* SCD 3 – Creating a current value field to include new data

### State the difference between Star and Snowflake schema

Below is the list of differences between star schema and snowflake schema:

img

### Define a Galaxy schema.

Galaxy schema, also known as Fact Constellation Schema, contains two fact tables along with dimensional tables. In other words, it can be called a combination of stars.

### What are the types of fact tables?

In the dimensional model, the fact table is the primary table, which contains facts and foreign keys to the dimension table. It is used for measurement in the business process. The fact table has three different types:

* **Additive**: All dimensions must have measures
* **Semi-Additive**: Measures must be added to only some dimensions and not all
* **Non-Additive**: Only contains some fundamental unit of measurement

### What are the types of dimension tables?

Joined via a foreign key, a dimension table includes the dimension of facts. It is also known as denormalized tables that offer descriptive characteristics of facts. Below are the types of dimension tables:

* Conformed dimensions
* Outrigger dimensions
* Shrunken rollup dimensions
* Dimension-to-dimension table joins
* Junk dimensions

### Define the surrogate key.

Surrogate key functions as a substitute for the natural primary key.

### Differentiate between View and Materialized View.

Below table highlights the difference between view and materialized view:

img

### Name the primary functions of dimensions

The primary functions of the dimensions are:

* Filtering
* Grouping
* Labeling

### As a data warehouse manager, what were your key job responsibilities in the previous company?

Some of my prime responsibilities are:

* Work on creating data warehouse process models
* Verify the integrity of warehouse data and ensure consistent changes
* Implement data extraction procedures
* Maintain data standards
* Handle data related troubleshooting
* Use different computer language and methods to perform data analysis
* Implement metadata processes
* Review data designs, codes, and test plans
* Use database management system software like Apache, MongoDB, Oracle to smoothly perform data warehousing functions
