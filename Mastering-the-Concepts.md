## Ecosystem Overview

Notes from the linked in course Data Science Foundations: Data Engineering, given by Ben Sullins

### System Overview

* Sources:
  * Real-Time Events [Streaming]
  * Data at Rest [Batch Data]

* Data Hub: Enterprise Repository, where data lands at some point

* Consumers
  * Analysts [SQL/Tools]
  * Apps [APIs]
  * Data Science [Tools / Machine Learning]

<img src="/ignacio-alorre/Data-Engineer/blob/master/_img/de1.png" alt="de1" width="800"/>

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

<img src="/ignacio-alorre/Data-Engineer/blob/master/_img/de2.png" alt="de2" width="800"/>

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

## Staging Data

### Loading and profiling data

First create a external table for ```stage_sales```

```sql
create database back_office;
use back_office;

create external table stage_sales (
	RowID string,
	OrderID string,
	OrderDate string,
	OrderMonthYear string,
	Quantity string,
	Quote string,
	DiscountPct string,
	Rate string,
	SaleAmount string,
	CustomerName string,
	CompanyName string,
	Sector string,
	Industry string,
	City string,
	ZipCode string,
	State string,
	Region string,
	ProjectCompleteDate string,
	DaystoComplete string,
	ProductKey string,
	ProductCategory string,
	ProductSubCategory string,
	Consultant string,
	Manager string,
	HourlyWage string,
	RowCount string,
	WageMargin string)
row format serde 'com.bizo.hive.serde.csv.CSVSerde'
WITH SERDEPROPERTIES (
  "separatorChar" = ",",
  "quoteChar"     = '"',
  "escapeChar"    = "\\"
)
LOCATION '/data/sales/'
tblproperties('skip.header.line.count'='1', 'serialization.null.format'='');
```

Create an audit table named ```audit_log```

```sql
create database audit;

create table audit.audit_log
(db string,
tbl string,
audit_type string,
message string,
tbl_key string,
cnt int,
ts timestamp);
```

Do a row count for the table

```sql
insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'table row count'
, cast(null as string)
, 'orderid'
, count(*)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
```

### Data Quality testing

Insert into ```audit_log``` table the count of records with some specific attributes having NULL values 

```sql
-- do a count where orderid is blank
insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'null business key count'
, 'business key is orderid'
, 'orderid'
, count(*)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
where orderid = '';

-- where orderdate is blank
insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'null value'
, 'orderdate is null table key is orderid'
, orderid
, cast(null as int)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
where orderdate = '';

-- where saleamount is blank
insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'null value'
, 'saleamount is null table key is orderid'
, orderid
, cast(null as int)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
where saleamount = '';

-- where city is missing

insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'null value'
, 'city is null table key is orderid'
, orderid
, cast(null as int)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
where city = '';

-- where state is missing

insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'null value'
, 'state is null table key is orderid'
, orderid
, cast(null as int)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
where state = '';

-- where zipcode is missing

insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'null value'
, 'zipcode is null table key is orderid'
, orderid
, cast(null as int)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
where zipcode = '';
```

Another round of Data Quality will log the number of records with invalid date values

```sql
insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'null/invalid value'
, 'orderdate is null/invalid table key is orderid'
, orderid
, cast(null as int)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
where from_unixtime(unix_timestamp(orderdate, 'yyyy-MM-dd')) is null;

-- where projectcompletedate is invalid
insert into table audit.audit_log
select 'back_office'
, 'stage_sales'
, 'null/invalid value'
, 'projectcompletedate is null/invalid table key is orderid'
, orderid
, cast(null as int)
, from_unixtime(unix_timestamp())
from back_office.stage_sales
where from_unixtime(unix_timestamp(projectcompletedate, 'yyyy-MM-dd')) is null;
```

## Cleansing Data

### Adding Data Types

The staging tables content all the fields as string types. For further analysis it is better to convert some of the fields into dates or numerical attributes

```sql
-- Create Table
create table cleansed_sales (
    RowID smallint,
    ClientID int,
    OrderID int,
    OrderDate date,
    OrderMonthYear date,
    Quantity int,
    Quote float,
    DiscountPct float,
    Rate float,
    SaleAmount float,
    CustomerName string,
    CompanyName string,
    Sector string,
    Industry string,
    City string,
    ZipCode string,
    State string,
    Region string,
    ProjectCompleteDate date,
    DaystoComplete int,
    ProductKey string,
    ProductCategory string,
    ProductSubCategory string,
    Consultant string,
    Manager string,
    HourlyWage float,
    RowCount int,
    WageMargin float);

-- Insert records from staging table with data types
insert into cleansed_sales
select cast(RowID as smallint) as RowID,
    cast(null as int) as ClientID,
    cast(OrderID as int) as OrderID,
    cast(OrderDate as date) as OrderDate,
    cast(OrderMonthYear as date) as OrderMonthYear,
    cast(Quantity as int) as Quantity,
    cast(Quote as float) as Quote,
    cast(DiscountPct as float) as DiscountPct,
    cast(Rate as float) as Rate,
    cast(SaleAmount as float) as SaleAmount,
    CustomerName,
    CompanyName,
    Sector,
    Industry,
    City,
    ZipCode,
    State,
    Region,
    cast(ProjectCompleteDate as date) as ProjectCompleteDate,
    cast(DaystoComplete as int) as DaysToComplete,
    ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    cast(HourlyWage as float) as HourlyWage,
    cast(RowCount as int) as RowCount,
    cast(WageMargin as float) as WageMargin
    from back_office.stage_sales;

-- do a row count for the table
insert into table audit.audit_log
select 'back_office'
, 'cleansed_sales'
, 'table row count'
, cast(null as string)
, 'orderid'
, count(*)
, from_unixtime(unix_timestamp())
from back_office.cleansed_sales
```

### Handling Missing Values

Filtering from ```stage_sales``` all rows with missing value for OrderID

```sql
-- Part 1 : Filter Rows with Missing OrderID

insert overwrite table cleansed_sales
select cast(RowID as smallint) as RowID,
    cast(null as int) as ClientID,
    cast(OrderID as int) as OrderID,
    cast(OrderDate as date) as OrderDate,
    cast(OrderMonthYear as date) as OrderMonthYear,
    cast(Quantity as int) as Quantity,
    cast(Quote as float) as Quote,
    cast(DiscountPct as float) as DiscountPct,
    cast(Rate as float) as Rate,
    cast(SaleAmount as float) as SaleAmount,
    CustomerName,
    CompanyName,
    Sector,
    Industry,
    City,
    ZipCode,
    State,
    Region,
    cast(ProjectCompleteDate as date) as ProjectCompleteDate,
    cast(DaystoComplete as int) as DaysToComplete,
    ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    cast(HourlyWage as float) as HourlyWage,
    cast(RowCount as int) as RowCount,
    cast(WageMargin as float) as WageMargin
    from back_office.stage_sales
    where OrderID <> '';
```
Replacing with a dummy value ```'9999-12-31'``` all invalid dates 

```sql
-- Part 2 : Replace Invalid Dates with '9999-12-31'

insert overwrite table cleansed_sales
select  RowID,
	null, -- ClientID
    OrderID,
    case when OrderDate = '' then '9999-12-31' 
         else OrderDate end as OrderDate,
    OrderMonthYear,
    Quantity,
    Quote,
    DiscountPct,
    Rate,
    SaleAmount,
    CustomerName,
    CompanyName,
    Sector,
    Industry,
    City,
    ZipCode,
    State,
    Region,
    ProjectCompleteDate,
    DaysToComplete,
    ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    HourlyWage,
    RowCount,
    WageMargin
    from sales_all_years;
```

Replacing blank product keys with the value ```#Unknown```

```sql
-- Part 3 : Replace blank product keys with #Unknown

insert overwrite table cleansed_sales
select  RowID,
	null, -- ClientID
    OrderID,
    OrderDate,
    OrderMonthYear,
    Quantity,
    Quote,
    DiscountPct,
    Rate,
    SaleAmount,
    CustomerName,
    CompanyName,
    Sector,
    Industry,
    City,
    ZipCode,
    State,
    Region,
    ProjectCompleteDate,
    DaysToComplete,
    case when ProductKey = '' then '#Unknown' 
         else ProductKey end as ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    HourlyWage,
    RowCount,
    WageMargin
    from sales_all_years;
```

Previous three steps combined into a single query

```sql
-- Final Script: Do all 3 in 1 step

insert overwrite table cleansed_sales
select  RowID,
	null, -- ClientID
    OrderID,
    case when OrderDate = '' then '9999-12-31' 
         else OrderDate end as OrderDate,
    OrderMonthYear,
    Quantity,
    Quote,
    DiscountPct,
    Rate,
    SaleAmount,
    CustomerName,
    CompanyName,
    Sector,
    Industry,
    City,
    ZipCode,
    State,
    Region,
    ProjectCompleteDate,
    DaysToComplete,
    case when ProductKey = '' then '#Unknown' 
         else ProductKey end as ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    HourlyWage,
    RowCount,
    WageMargin
    from back_office.stage_sales
    where OrderID <> '';
```

### Verifying Addresses

With the help of look up table, we are going to verify the city code matches with the city name

```sql
create table zipcode_lookup(
    zipcode string,
    type string,
    decommissioned string,
    primary_city string,
    acceptable_cities string,
    unacceptable_cities string,
    state string,
    county string,
    timezone string,
    area_codes string,
    world_region string,
    country string,
    latitude float,
    longitude float,
    irs_estimated_population_2014 bigint)
row format serde 'com.bizo.hive.serde.csv.CSVSerde'
WITH SERDEPROPERTIES (
  "separatorChar" = ",",
  "quoteChar"     = '"',
  "escapeChar"    = "\\"
)
location '/data/zipcode'
tblproperties('skip.header.line.count'='1', 'serialization.null.format'='');

-- Find all rows where city or state differ

select  s.city as s_city
    ,z.primary_city as z_city
    , s.state as s_state
    , z.state as z_state
    from back_office.cleansed_sales s left join
    zipcode_lookup z on s.zipcode = z.zipcode
    where s.City <> z.primary_city or s.state <> z.state

-- Fill in zip codes from zipcode look up table

insert overwrite table back_office.cleansed_sales
select  RowID,
	null, --client id
    OrderID,
    OrderDate,
    OrderMonthYear,
    Quantity,
    Quote,
    DiscountPct,
    Rate,
    SaleAmount,
    CustomerName,
    CompanyName,
    Sector,
    Industry,
    coalesce(z.primary_city, s.city) as City,
    s.ZipCode,
    coalesce(z.state, s.state) as State,
    Region,
    ProjectCompleteDate,
    DaysToComplete,
	ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    HourlyWage,
    RowCount,
    WageMargin
    from back_office.cleansed_sales s 
    left join default.zipcode_lookup z on s.zipcode = z.zipcode
```

## Conforming Data

### Performing master data lookups

```sql

-- Part 1: Create Client Tables

create table back_office.stage_clients (
    ClientID            string,
    Name                string,
    Symbol              string,
    LastSale            string,
    MarketCapLabel      string,
    MarketCapAmount     string,
    IPOyear             string,
    Sector              string,
    industry            string,
    SummaryQuote        string
)
row format serde 'com.bizo.hive.serde.csv.CSVSerde'
WITH SERDEPROPERTIES (
  "separatorChar" = ",",
  "quoteChar"     = '"',
  "escapeChar"    = "\\"
)
location '/data/clients/'
tblproperties('serialization.null.format'='');

-- Part 2: Add data types for clients table

create table back_office.cleansed_clients (
    ClientID            int,
    Name                string,
    Symbol              string,
    LastSale            double,
    MarketCapLabel      string,
    MarketCapAmount     bigint,
    IPOyear             int,
    Sector              string,
    industry            string,
    SummaryQuote        string
)

-- Part 3: Load cleansed_clients
insert into back_office.cleansed_clients
select    cast(ClientID as int) as ClientID,
    Name,
    Symbol,
    LastSale,
    MarketCapLabel,
    cast(MarketCapAmount as bigint) as MarketCapAmount,
    cast(IPOyear as int) as IPOyear,
    Sector              string,
    industry            string,
    SummaryQuote        string 
from back_office.stage_clients


-- Part 4: Update sales table with clientIDs
insert overwrite table back_office.cleansed_sales
select  RowID,
	c.ClientID,
    OrderID,
    OrderDate,
    OrderMonthYear,
    Quantity,
    Quote,
    DiscountPct,
    Rate,
    SaleAmount,
    CustomerName,
    CompanyName,
    s.Sector,
    s.Industry,
    City,
    ZipCode,
    State,
    Region,
    ProjectCompleteDate,
    DaysToComplete,
	ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    HourlyWage,
    RowCount,
    WageMargin
    from back_office.cleansed_sales s
    left join back_office.cleansed_clients c on s.companyname = c.name;
```

[TODO]: Handling inferred members

## Delivery Analytical Data Sets

Loading the star schema

<img src="/ignacio-alorre/Data-Engineer/blob/master/_img/de1.png" alt="de1" width="800"/>

### Loading Dimensional tables

First we load some of the dimensional tables from the Star Schema. We use the Conforming Data layer as source

```sql
-- 5.2 Loading Dimension Tables
use default;

-- Part 1: Create Client Dimension Table
create table clients (
    ClientID            int,
    Name                string,
    Symbol              string,
    LastSale            double,
    MarketCapLabel      string,
    MarketCapAmount     bigint,
    IPOyear             int,
    Sector              string,
    industry            string,
    SummaryQuote        string
);

-- Part 2: Load Client Table

insert overwrite table default.clients
select ClientID,
    Name,
    Symbol,
    LastSale,
    MarketCapLabel,
    MarketCapAmount,
    IPOyear,
    Sector,
    industry,
    SummaryQuote 
from back_office.cleansed_clients
```

### Loading fact tables

Then we load the fact table ```sales_all_years```

```sql
-- 5.3 Loading Fact Tables

-- Part 1: Create Fact Table
create table default.sales_all_years (
	RowID smallint,
	ClientID int,
	OrderID int,
	OrderDate date,
	OrderMonthYear date,
	Quantity int,
	Quote float,
	DiscountPct float,
	Rate float,
	SaleAmount float,
	CustomerName string,
	CompanyName string,
	Sector string,
	Industry string,
	City string,
	ZipCode string,
	State string,
	Region string,
	ProjectCompleteDate date,
	DaystoComplete int,
	ProductKey string,
	ProductCategory string,
	ProductSubCategory string,
	Consultant string,
	Manager string,
	HourlyWage float,
	RowCount int,
	WageMargin float);
	

-- 5.3.1 go from cleansed to the production database

use default;

insert overwrite table default.sales_all_years
select RowID,
	ClientID,
    OrderID,
    OrderDate,
    OrderMonthYear,
    Quantity,
    Quote,
    DiscountPct,
    Rate,
    SaleAmount,
    CustomerName,
    CompanyName,
    Sector,
    Industry,
    City,
    ZipCode,
    State,
    Region,
    ProjectCompleteDate,
    DaysToComplete,
	ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    HourlyWage,
    RowCount,
    WageMargin
from back_office.cleansed_sales

-- 5.3.2 do a row count after it loads and audit the count

insert into table audit.audit_log
select 'default'
, 'sales_all_years'
, 'row count'
, ''
, 'orderid'
, count(*)
, from_unixtime(unix_timestamp())
from default.sales_all_years

```

### Creating views

Finally we create views on top of the tables flatten some values (date values)

```sql
-- 5.4 Creating Views

use default;

create view vw_sales_all_years as
select  RowID,
	ClientID,
    OrderID,
    OrderDate,
    OrderMonthYear,
    Quantity,
    Quote,
    DiscountPct,
    Rate,
    SaleAmount,
    CustomerName,
    CompanyName,
    Sector,
    Industry,
    City,
    ZipCode,
    State,
    Region,
    ProjectCompleteDate,
    DaysToComplete,
	ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    HourlyWage,
    RowCount,
    WageMargin,
    datediff(projectcompletedate, orderdate) as ProjectDuration,
    (saleamount * wagemargin) as ProfitAmount
from sales_all_years;

-- now check how your view looks with the added calculated columns

select *
from vw_sales_all_years;

-- 5.3.2 denormalize client dimension onto sales fact

create view vw_sales_flattened as
select  RowID,
	s.ClientID,
    OrderID,
    OrderDate,
    OrderMonthYear,
    Quantity,
    Quote,
    DiscountPct,
    Rate,
    SaleAmount,
    CustomerName,
    CompanyName,
    s.Sector,
    s.Industry,
    City,
    ZipCode,
    State,
    Region,
    ProjectCompleteDate,
    DaysToComplete,
	ProductKey,
    ProductCategory,
    ProductSubCategory,
    Consultant,
    Manager,
    HourlyWage,
    RowCount,
    WageMargin,
    datediff(projectcompletedate, orderdate) as ProjectDuration,
    (saleamount * wagemargin) as ProfitAmount,
    c.symbol,
    c.lastsale,
    c.marketcaplabel,
    c.marketcapamount,
    c.ipoyear,
    c.summaryquote
from sales_all_years s
left join clients c on s.clientid = c.clientid;

-- now check your view

select *
from vw_sales_flattened;

-- 5.3.3 created aggregated table for monthly metrics

create view vw_sales_monthly as
select OrderMonth
, OrderYear
, FirstOfTheMonth
,count(*) as OrderCount
,sum(SaleAmount) as SalesTotal
,avg(Quantity) as AvgOrderSize
from
(
select month(orderdate) as OrderMonth
,year(orderdate) as OrderYear
,date_add(orderdate,-(day(orderdate)-1)) as FirstOfTheMonth
,SaleAmount
,Quantity
from sales_all_years
) a
group by OrderMonth
, OrderYear
, FirstOfTheMonth

-- now check your view

select *
from vw_sales_monthly;
```
