## Evolution of Databases

### 1- RDBMS

The key bottleneck in these systems is that almost all these databases responded to user query by doing disk reads (which are slow) and by bringing all the data into memory buffer and then performing joins and other filter conditions.

In case of multiple requests, each query would wait for the compute resources based on the RDBMS’s algorithm. As the data volumes increased the limitation of this shared architecture approach quickly became apparent.

Examples of RDBMS:
* SQL Server
* Oracle
* MySQL

[TODO: Link with the RDBMS page for further information]

### 2- MPP

The next evolution was MPP (massive parallel processing) databases. In these systems, instead of a single memory buffer and disk architecture, the system was broken into several mini compute units, each with its own CPU/Memory/Disk.

Each compute unit would work independently on the data required for a given query request, which was broken into multiple chunks and fed into these units. This architecture parallelized the operations and massively improved the throughput.

This approach has two disadvantages:

* These MPP appliances were really expensive, a single rack appliance could potentially run into million+
* Scaling out was still an issue, you could by the biggest appliance (and scale vertically), however there was no easy way to add more compute or storage to the existing applicance i.e horizontal scaling.

### 3- MPP-Columnar

The columnar databases stores data in column blocks rather than blocks of rows. This translates to much better compression, since most column values are of same type, and reduced IO. Some MPPs like Redshift/Teradata fused the columnar architecture with MPP with greate success.

Examples of MPP and MPP-Columnar:

* Teradata Database
* Microsoft SQL server
* Oracle Database
* PostgreSQL
* MySQL

[TODO: Add link with MPP information]

### 4- Distributed FS

Hadoop, by using the MapReduce framework, solve both of the MPP limitations. It parallelizes the operations and at the same time runs on cheap commodity servers and allows you to start as small as you like and lets you keep adding nodes horizontally as your business grows. Again, this approach has got two key issues:

* The MapReduce paradigm was written by Java developers and it required to code verbose JAva programs for simple database operations. In addition, implementing and managing Hadoop clusters can get complicated and requires lots of engineers.

* The MapReduce again uses disk reads (even though in parallel) which are in general slow.

### 5- Distributed In-Memory Data Processing/Query Engines

This new approach has no disk reads and user friendly SQL interface. This technology is fast as MPP, easy as RDBMS and scalable as Hadoop. The leaders in this space were Spark as a data processing engine and Impala/Presto as the query engine.

One problem still unresolved at this point is effort to install and manage the in-memory clusters and other related dev-ops tasks.

### 6- Cloud Based Distributed In-Memory Engines

Cloud vendors like AWS, Azure or Google Cloud offer SAAS/PaaS models that hides the operational details for managing in-memory engines and offer ability to scale up or down based on demand. 

They offer host of additional services like file storage, disaster recovery, load balancing, automatic backups, automated maintenance etc. which allows companies to focus on their core competencies rather than struggling with the infrastructure detail.

## Challenges

* Proof of concepts are conducted on infrastructure and on assortment of tools & technologies

* Decisions need to be made regarding hosting (Cloud vs On-prem), types of database to use (NoSQL vs columnar), which application construct (Java vs Python) to use, how to do data access, how to automate the monitoring & alerting among other things.

* The project starts and soon data is being piped through pieces of software. This may be Hadoop or Spark, some NoSQL store, thousands of lines of application code are generating hundreds of alerts with no much documentation.

* Soon data issues arrive, developers are spending nights & weekends figuring things out. Most of the data is file based or hiding in log file making it harder to analyse.

* Every new piece of software requires backups, disaster recovery, ability to upgrade without impacting business, dev-ops support, ability to talk to other pieces of software seamlessly among other things.

* A key resource (or two) leave, managers are now wary of disturbing the few people who completely understand the core systems. New folks are brought in. The planning & scrum meetings run like a never-ending drudgery

### Goals 

* **Scalability**: Everything should be designed to account for additional business & data

* **Performance**: The data load & access by all stake holders should be reasonable efficient

* **Maintenance**: The data stack and underlying infrastructure should adhere to rule of thumb that it should be easy to maintain and upgrade.

* **Data Issues**: Any person on the team should be able to review the production data issue and handle it effectively

* **Reruns**: Everything should be written with the premise that data is bad and will be revised. Design the system to require No (or minimal) manual intervention for reruns

* **No Expertise Silos**: Any data engineer should be able to work on any part of the product and get productive quickly. Things should be consistent and easy.

* **Monitoring & Alerts**: Data flow should be monitored and should generate reasonable number of meaningful alerts (not too much and not too little)

## Architecture & Design

### 1. Reduce Complexity (minimize writing application code for data movement)

**<u>a. Buy Strategy</u>**

There are plenty of 'off the shelf data integration tools' which only purpose is to gather data & events from every conceivable source and bring it to the door of your staging area. In the process these tools can replicate, cleanse, transform, de-duplicate, sort and perform other data functions using mostly drag&drop functionality.

Additionally, they have drivers and plugins for most of the common tools used in the industry making the integration a breeze. Some of the common ETL integrator tools:
* Snowplow Analytics
* Stitch Data
* Five Tran

**<u>b. Build Strategy</u>**

There is another class of tools which provide a nice GUI wrapper for writing transformation and have built-in support for  tasks like opening & reading files, copying data, looping through a piece of code, scheduling etc
* Pentaho Data Integration (was known as Kettle)
* DBT

**Follow DRY[Don’t Repeat Yourself] Principle**

Main aim of which is to reduce repetition of code, increasing maintainability.

The paradigm in the big data industry is shifting from writing bulky MapReduce to minimizing writing application code.

**Job Orchestration**

Do not write any code for scheduling jobs, defining dependencies, monitoring and so forth. These are various tools available in the marketplace which provide this feature off the shelf.

**Tips**

* More application code = more complexity
* Do not write a single line of code that somebody has already written and packaged

### 2. Embrace Databases & SQL as Core Transformation Engine of Big Data Pipeline

Even it seems NoSQL databases better SQL one, there are still some disadventages of using NoSQL:

* Each NoSQL database offered its own unique query language which requires time & effort to learn

* Writing code in Java or other application languages for performing ETL tasks increases the complexity

* Lack of maturity (compared to SQL) in the NoSQL languages


* NoSQL databases don't have the reliability functions which Relational Databases have (basically don't support ACID)

  * This also means that NoSQL databases offer consistency in performance and scalability

* In order to support ACID, developers will have to implement their own code, making their systems more complex

  * This may reduce the number of safe applications that commit transactions, for example bank systems

* NoSQL is not compatible with SQL

  * Note: Some NoSQL management systems do use a Structured Query Language
  * This means that you will need a manual query language, making things slower and more complex

* NoSQL are very new compared to Relational Databases, which means that are far less stable and may have a lot less functionalities

[TODO: Link with article about NoSQL]

The modern databases have incredible number of features built into SQL like lambda functions, maps, row to column (and vice-versa), geospatial functions, analytical function, approximations, statistical analysis, map & reduce functions, predicate pushdown etc. These can accommodate any business scenario and I would go as far as to state that 98% of the business problem can be expressed in SQL and for the remaining you can define a UDF (in a concise language like Python) and use in your SQL function.

Here are some of the best practices for using Databases/SQL:

* **All the business logic & transformation should be written in SQL**. You can wrap the SQL in Python or ETL tool of your choice for housekeeping tasks (logging, exceptions etc.)

* **For complex functional use cases**, **break down the SQL into** a either a **series of CTE** (common table expression) or **break the query** by **loading** the **data into a stage table** (a technique called ELT: extract, load and then transform)

* Use **in-memory data processing engine** like **Spark** for **heavy duty ETL** and **in-memory query engine** like **Impala** for **data access**. Both have native support for SQL

* Use ETL integration tools to get the data to staging area and then use SQL to perform transformations and load into the final warehouse or datamart.

**<u>Advantages of embracing Database/SQL approach</u>**

i. SQL contains pre-built syntax to encapsulate complex logic in powerful constructs or built-in functions. This means that development & testing time is greatly reduced simply because significantly less lines of codes are being written and SQL is relatively easy to understand and follow

ii. The business logic of the code can be simply deduced by reviewing the SQL, no need to follow & understand the complex worklow of an application program. This means ramp up time for someone coming in new is significantly reduced.

iii. Developer is no longer a bottleneck in case of production issue. Any engineer, analyst, SDET, QA or a technical person can understand transformation written in SQL and help in reproducing the issue and troubleshooting. 

iv. Data engineers are not bogged down in application management and other details, they can focus on data and internalize the data structures much better

**<u>lag(column_name) over (partition by household order by date desc)</u>**

**Tips**<br>
* All transformations & business logic should be written in SQL
* Implement separation between data storage & compute

## Ensure Data Quality

If the customers and end users can’t trust your data, everything else is a moot point. It is the single most important factor that will determine if your big data analytics platform would succeed or fail, and yet there are no clear or simple formulas to determine the data quality. Some guidelines:

### Build In-line Validation in the Data Pipeline

The big data should be validated before loading into production. Every pipeline should have a A/B swap built at the end:

* As a step before the last step, load the final data into staging tables

* Run the inline validation steps which are driven through metadata driven model. This model allows you to define any validation, written in SQL and attache that to a ETL job. The framework would read the meta entries, at the end of each job and would execute them and compare the results with the threshold

* If any of the validation fails, then fails the job, otherwise copy the data from staging into production

* Manage in-line validation steps through metadata driven architecture (See data date model diagram below)

* Automate the whole process

* Validation steps should include both process checks (counts, duplicate, etc) and functional checks (do the numbers make sense, comparison to a known set, etc)

### Build Test Scaffolding Around Data Pipeline

Data pipelines are constantly evolving, and require frequent deployment and changes to production. In complex pipeline system a change to one job can potentially have impact across multiple dependent jobs and underlying tables all of which are live in production. 

A single change can have the capability of de-stabilizing your entire pipeline and as such we need to have confidence that it would not do so, before deploying to production.

Every well design data pipeline should supported by a scaffolding which contains test cases and regression to spot any potential failure. The test cases can be defined in plain English using Behavior Driven Development (BDD) framework which are supported by pre-built packages in Python, which can be easily modified to ensure that all scenarios are tested before we deploy the changes.

**<u>Common Types of scenarios to create test case for</u>**

* Do the database and all the tables underlying (being used in the pipeline) exists?

* Do all the requisite columns exist with the datatype you expect?

* Are the counts of data being produced by the pipelines around the (pre-defined) threshold?

* Do the transformations on the test data produce the results you expect?

This gives enormous amount of confidence to engineering management and reduces the errors and in general creates a seamless process of development & deployment

**<u>Tips for building the sandbox scaffolding</u>**

* Create & deploy docker containers frameworks which contains all the underlying application images talking to each other

* Create sample test data for ETL job which can have all scenarios validated

* Write the BDDs for each job and the corresponding Python functions

* Isolate the test cases by executing the test in sandbox docker container

* Other than for metadata, minimize the use of functional data & databases (to avoid any contamination from other processes)

* Fail the test case if any of the behavior driven test cases fail, automate this within your deployment framework

### Build Dashboards for monitoring & alerts

All the key data structures like critical facts, dimensions, data extracts being delivered to client should be monitored for trend and anomalies. Build a metadata driven metrics data model which publish the metrics to a dashboard automatically. Any developer, analyst, operations engineer should be able to publish new metrics by just adding a new entry to the metadata model. Dashboard should be configured to send alerts whenever there is breach of threshold which can be defined in the metadata

Some of the common metrics to publish:

* Total counts
* Counts per standard unit (like Household or Customer)
* Trend analysis using time series data for historical load
* Any metrics required by business
* Anamoly detection

A sample data model to design the metadata driven validations and dashboard

img

**Tips**<br>
Do not inundate the engineering teams with alerts, think through the alerting threshold or nobody will pay attention (which defeats the whole purpose)

## Spend Time on designing Data Model & Data Access layer

The modern big data engines come with incredible compute power which gives an illusion that we can just throw the data in a file, build schema on the fly and run with it. This works for a while but ultimately it doesn’t scale.

You don’t want to always keep adding more capacity but increase the efficiency of your system through good design & architecture. Here are key design points:

### Components

Most of the big data analysis is done for the purpose of analytics, reporting and business research. A poor practice is to throw random data and pointing powerful clusters at it for access. A good strong design reduces chaos and increases efficiency and should have the following components:

* **Data Lake** — This is where all your raw or near raw data lives. Always have this, otherwise there is no way to reconcile any data issues in your system and re-processing will be extremely hard

* **Dimensional Warehouse** — Traditional fact-dimension model, we don’t want to build summary tables directly from staging area because in case a dimension needs to be restated, the facts will also need to be rebuilt (which can get very expensive for large datasets). We need isolation of different data streams in a dimensional model so that they can breathe on their without impacting others. In some scenarios Elasticsearch technologies can also make sense for large quantity of un-structured data.

* **Summarized tables** — The combination of fact & dimensions at a grain required by most queries & end users. This will save on the joins and speed up the end user queries

Even if your raw data is schema-less or log files, we should still strive for structure for the efficiency of data access

### Partitioning

Spend time in understanding the data access patterns and deciding the physical partition keys. A well partitioned data store not only reduces skews but minimized the query IO. Some of the data engines like Spark allows you to re-partition the data on fly which can be very useful

### Data as Service

Spend time on thinking how applications and business users will access data. Create API end points for the most popular or frequent data demand and publish that enterprise wide.

### Eliminate Dark Data

All the data in any stage of the ETL pipeline (staging, warehouse, logs, aggregate, metadata) should be easily accessible to all users preferably from a single platform (like SuperSet, Jupyter etc). The more accessible data is, it’s adoption rate and quality will get better. A simple query or an API end point should all it takes to get to the data. The data should not be hidden in log files, JSON, inaccessible data files etc.

### High Availability & Disaster recovery 

Whether the data is stored in distributed file systems like HDFS or object stores like S3 or any type of database, the golden rule of data engineering practice is that everything that can fail will fail. Every piece of critical and business data needs to have backup which can be recovered during crashes. Based on the business needs choose the high availability or disaster recovery (or both) strategy. Never skimp on this.

**Tips**:
* Build Warehouse/DataMart as the end point of Big Data Pipeline to enable data analytics & other data access efficiently
* A data engineer is a librarian of data warehouse, how things are ingested, arranged and extracted from a warehouse falls squarely on the data engineer’s shoulders

## Never ingest a File

Every Big Data ecosystem needs to ingest various files from multiple clients, vendors, partners. They probably would also need to generate extracts as well for the clients & downstream systems. If you write an ETL to ingest one file (which came to you as an urgent business requirement), then you would probably end up:

- Writing new ETL for second file (and third and fourth..)
- Maintaining those ETLs and getting involved every time a column needs to added or altered
- Spending lot of time managing the complexity around this growing code base

### Recommendations

* Never write an ETL to ingest a file, instead write a meta driven framework to ingest any file or to produce any extract.

* The core logic should be driven by SQL stored in meta tables

* Define the column structure in meta tables and the task to add/edit a column should reside with the support teams and not with core development (I refuse to sit in any such meetings)

* The framework should read the data structure dynamically based on column definition in meta tables, which allows operation to easily add/alter/delete a column

* A wrapper program when triggered, should read the meta entries and execute the SQLs accordingly

A sample Data Model of such metadata framework

img

**Tips**<br>
Automate the mundane tasks using metadata driven architecture, ingesting different types of files should not add to complexity

## Pipeline should be built for Reliability & Scalability

### Reruns

In case of restatement of source data (for whatever reason) or catastrophic failure, it is sometimes necessary to rerun the ETL job. The ETL job should checkpoint and be able to rerun without any code change or human effort (other than that required to restart a job). This can be achieved using meta-data driven ETL pipeline where each job is checkpointing it’s status and every transformation is re-runnable. Example — use “Insert overwrite” instead of “insert into” to make the insert step re-usable

### Monitoring

At any point, using one query (or a UI) you should be able to tell what is the status of the batch process, what jobs have been run and what stage are they currently executing (or stuck). It would make operation’s life immensely easier if there is UI on top of the data model to monitor and review the state of the pipeline. There are bunch of 'off the shelf options' available as well for monitoring (eg — Airflow), however each of these options in-turn require extra code & dev-ops.

### Auto-Scaling

The pipeline should scale as per the load. Having a 24/7 cluster is immensely wasteful (unless you are active every moment) and with current technology this can be built relatively easily. Example — Based on the trigger, AWS EMR clusters can wake up, run a specific or sequence of ETL jobs and then kill themselves. Based on the data loads, the cluster configuration can scale up or down.

**Tips**
* Only pay for what you use
* Using metadata driven architecture for validations/reruns/monitoring will reduce complexity, increase productivity and in general reduce the stress on data engineering teams

img

## Spend time on choosing tech stack

There is not more one database or technology which can solve all our problems. Here is a partial list of types of databases available:

* Relational Document Columnar
* Key-Value Graph Distributed
* MPP Time-Series Object
* In-Memory Ledger

Two rules of thumb when choosing a tech stack:

* Every new piece of technology will require overheads like dev-ops, security roles, backup strategy, user provisioning, training, support, etc. 

* It is much more efficient to use a specialized product than trying to build all uses cases in a general purpose product. For example: If you need to store time-series data, the access will be much more efficient from a time-series database than a traditional RDBMS. However, there is a limit to how many specialized products can be or should be used, every organization needs to figure our the right balance.

For Analytics use, it makes sense to choose the latest generation of databases & ETL technologies i.e cloud based in-memory SQL engine and cloud based in-memory data processing. Test out multiple offerings using [Amdahl's Law](https://en.wikipedia.org/wiki/Amdahl%27s_law) to ensure we know the upper limit of number of parallel jobs that can be executed on a given offering.

## Best Practices

### An abstraction layer minimizes data movement

If data is spread across multiple databases or data stores, create an abstraction layer using a technology which can talk to disparate data sources without having to move them. Eg- Presto can natively connect to 20+ data sources and use them in a single query as if all data sources are on a single cluster.

If data is spread across multiple file systems across multiple vendors (HDFS, S3, Azure) then create an abstraction layer using something which can act as a data access layer between compute & storage

### Implement separation between storage & compute

The data in general should not get tied up with a specific vendor and database. Flexibility is a great enabler. Store the data in a storage device such as S3, which allows you to point any of the technologies like Spark, Athena, Redshift Spectrum, Presto, Hadoop, Vertica etc on your data and run the engine. This not only future proofs your big data system (and allows you to use the shiny new thing when it comes along) but it removes the need for creating multiple silos for the same data store.

### Columnar Compression

Always store the final aggregate (which is exposed for end user queries) data in compressed form preferably using columnar file system like Parquet, ORC etc.

### Notebooks

Use notebooks such as Jupyter, iPython etc for visualization, prototyping and exploratory analysis. It is quick and efficient way of understanding data before you model or ingest it. If possible create parametrized notebook templates with standard functions & business use case built-in such as data review, data audit, common graphs & plots etc. which can be quickly utilized by any engineer or analyst.

### If you don't need Streaming, avoid it

If your Big Data universe cater primarily to the analytics business (as most do) and analytics data is needed or accessed by the next day then you probably do not need real time streaming load of your data. The streaming infrastructure is notoriously unstable and very difficult to manage.

### Containers

Use popular container service like Dockers to develop the data pipelines and isolate the test cases within a developer sandbox. The container services also provide easy to scale up or down based on demand. Containers are hugely helpful for improving security, reproducibility, and scalability in software development

### Distributed Computing is your best friend

Do not perform any operation on the data that is not distributed and parallel-ized. For example, one common mistake people do is they would run the core transformation in SQL (which is distributed) and then store the resulting output into a file using a single threaded application call. A better approach would be to create the file using the database CTAS operation and specifying your file parameters.

### Approximation Algorithms

Use approximation algorithms where speed is of essence and the user is okay with small margin of error in the output. Databases like Snowflake, Presto provide these sort of approximate functions built into SQL. They reduce the query time on a large dataset significantly

## Security

Best practices for building security framework for Big Data Ecosystem:
* Always encrypt the data in transit and at rest
* All users should have their own access ids with limited read access to production.
* Only the process ids should have read/write access to prod. The process ids should be directly configured into the job orchestration tool
* Always implement backup at a remote location and plan for High Availability & Disaster Recovery (HA/DR) framework
* Use specialized tools to audit & handle personally identifiable information (PII)
* Control data access through views, don’t expose the core tables directly
* Use & leverage centralized data catalogs
* The cloud data center should be fortified using VPC and other cloud vendor’s best recommendations
* Always test for SQL injections, DoS and other common threat vectors
* All API calls should be wrapped by authentication key

**Sources**

* https://medium.com/@mrashish/design-strategies-for-building-big-data-pipelines-4c11affd47f3