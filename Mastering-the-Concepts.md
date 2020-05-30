## Ecosystem Overview

### System Overview

* Sources:
  * Real-Time Events [Streaming]
  * Data at Rest [Batch Data]

* Data Hub: Enterprise Repository, where data lands at some point

* Consumers
  * Analysts [SQL/Tools]
  * Apps [APIs]
  * Data Science [Tools / Machine Learning]

img

**<u>Data Hub</u>**

* **Backend**: Where data is prepared
  * Staging: Here we are landing a copy from the original system so we can use [No cleansing or transformation on this data]
  * Cleansing: We operate on the Staging data by clearing it up based on our business requirements [We unified dates, we may replace null values or validate fields like emails/phones]
  * Conforming: Conform data to the standards our analyst are expecting it. For example extracting ID fields from Master Data tables, Generating new ids where required, calculating specific metrics for analysts
* **Frontend**: Where data is served
  * Delivered: New data is inserted on existing datasets or it may be required to updated existing rows with the new data [UPSERT]. All this happens without involving or impacting the consumers. Ideally this data should be clean, with an audit of changes and structured in an easy way to understand.

### Star Schema Design Overview

* On the front end database we generally build Star Schemas, also known as **Data Mart**.
* A **Star Schema** is really just this data mart design pattern, consisting of **fact and dimension tables**.

**<u>Facts</u>**<br>
* **Subject** of Analysis: sales, website visits, online orders
* Generally **Numerical**: Numbers we aggregate them, summarise them...
* **Atomic Grain**: This is the lowest level of detail, the detail that the event actually occurs in. For example: If someone visit a website we want to know the timestamp when it happen, the page he visit, the browser used... But here we will not have how many people visit the website, that would be summary of my atomic fact level data.
* **Multiple Types**: Often we think of them as just an event log, a transaction record of events that have occurred.
* **Additive and Semi-Additive**: We can add this numbers up.

**<u>Dimensions</u>**<br>
* **Context** of Analysis: so for the sales case, we may think on sales by country, sales by product line, sales by customer
* Mostly **Textual**
* **Slowly Changing**: As things change over time, we are going to record history of that, and this is one of the designing challenges of dimensions.
* **Contain Attributes**: Names of things, categories...
* **Slice and Dice**: Means using a dimension value to filter the data

img

We can see in the middle we have the Facts table and one join away we have all the attributes we may need to enrich the Fact elements with a dimension.

### Where does data engineering fit?

**<u>Data Engineering Responsibilities</u>**
* **Data Ops Tasks**: Operations that keep our system up and running, ie. dealing with Infrastructure,  dealing with availability and performance of the system
* **Data Prep**aration: Staging, Cleansing Conforming, Delivering
* **Data Interfaces**: APIs, Query Tool Compatibility

### Components of a good data pipeline

* **Stage** 
  * What we will do is create data profiles showing basic information about the incoming data feed. 
  * Row counts will be logged for future reference in the process 
  * Quality checks will be run to test for things like percentage of null values in important columns.

* **Cleanse**
  * Logging things like null values that are mising, any IDs that aren't there
  * Notification of problems like city & city code which doesn't match up
  * If needed rollback any operations here which may cause a more systemic failure down the line

* **Conform**
  * A in more detail monitoring and perform a go or no go check. This check will determine if it is safe to proceed (we can use errors logged in the previous steps)
  * SMS messages going out to the data ops team
  * Finally we need to run Data Quality Checks

* **Deliver**
  * If need be, perform an automated rollback. Example, checking the overall sales figures, if they fall outside two standard deviations of a four week moving average, they are probably wrong. Would be safer to delete the updates, rollback 
those changes 
  * It is required to Notify everybody involved, also our customers
  * Logging the full account of what occurred and where to go to resolve any issues


