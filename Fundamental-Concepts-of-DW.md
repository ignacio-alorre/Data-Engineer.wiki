## Gathering Business Requirements and Data Realities

As first step it is required to understand the needs of the business as well as the realities of the underlying source data. You can understand their objectives based on KPIs (key performance indicators), compelling business issues, decision-making processes and supporting analytic needs. At the same time, data realities are uncovered by meeting with source system experts and doing high-level data profiling to assess data facts

## Four-Step Dimensional Design Process

The four key decisions made during the design of a dimensional model include:

* Select the business process
* Declare the grain
* Identify the dimensions
* Identify the facts

After following this process the design team determines the table and column names, sample domain values and business rules. Business data governance representatives must participate in this detailed design activity to ensure business buy-in

### 1- Selecting the Business Processes

Business processes are the operational activities performed by your organization, such as taking an order, processing an insurance claim, registering students for a class or snapshotting every account each month. Business process events generate or capture performance metrics that translate into facts in a fact table. Most fact tables focus on the results of a single business process. Choosing the process is important because it defines a specific design target and allows the grain, dimensions and facts to be declared.

Each business process corresponds to a row in the enterprise data warehouse bus matrix

### 2- Declaring the Grain

Declaring the grain is the pivotal step in a dimensional design. The grain establishes exactly what a single fact table row represents. The grain declaration becomes a binding contract on the design. 

The grain must be declared before choosing dimensions or facts because every candidate dimension or fact must be consistent with the grain. This consistency enforces a uniformity on all dimensional designs that is critical to BI application performance and ease of use.

Atomic grain refers to the lowest level at which data is captured by a given business process. We strongly encourage you to start by focusing on atomic-grained data because it withstands the assault of unpredictable user queries; rolled-up summary grains are important to performance tunning, but they pre-suppose the business's common questions.

Each proposed fact table grain results in a separate physical table; different grains must not be mixed in the same fact table.

### 3- Identifying the Dimension (For descriptive context)

Dimensions provide the "Who, What, Where, when, Why and How" context surrounding a business process event. 

Dimension tables contain the descriptive attributes used by BI applications for filtering and grouping the facts. 

With the grain of a fact table firmly in mind, all the possible dimensions can be identified. Whenever possible, a dimension should be single valued when associated with a given fact row.

Dimension tables are sometimes called the “soul” of the data warehouse because they contain the entry points and descriptive labels that enable the DW/BI system to be leveraged for business analysis. A disproportionate amount of effort is put into the data governance and development of dimension tables because they are the drivers of the user’s BI experience.

### 4- Identifying the Facts (For Measurements)

Facts are the measurements that result from a business process event and are almost always numeric. A **single fact table row has a one-to-one relationship to a measurement event** as described by the fact table’s grain. 

Thus a fact table corresponds to a physical observable event, and not to the demands of a particular report. Within a fact table, only facts consistent with the declared grain are allowed. For example, in a retail sales transaction, the quantity of a product sold and its extended price are good facts, whereas the store manager’s salary is disallowed.