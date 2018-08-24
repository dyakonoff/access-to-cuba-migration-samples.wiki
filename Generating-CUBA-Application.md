Now, after we have completed the preparations it's tme to generate new CUBA application from the Northwind database.
Let's go th

#### 1. Create a new project with CUBA studio

![cuba-01-new-project](images/cuba-01-new-project.png)

#### 2. Set up DB connection parameters

You need to specify connection parameters for your MS SQL database. Please note, that MS SQL server should allow TCP/IP connection and have SQL Server Authentication (login and password) enabled.

Enable the **SQL Server and Windows Authentication** mode and **_sa_** user to login as it is shown [here](https://msdn.microsoft.com/en-us/library/ms188670.aspx). Remember the password for **_sa_**, it will be used for connecting to the database from our CUBA application

![mssql-01-configuration](images/mssql-01-configuration.png)

Then we need to configure MS SQL server and enable TCP/IP access.

![mssql-network-configuration](images/mssql-network-configuration.png)

Next, let's open CUBA Studio and choose database type of **MS SQL Server 2012+** at the project properties tab, enter the MS SQL Server address and newly migrated Northwind database name as well ass user & password to get connected to this DB.

Click **Test connection** button to check if connection parameters are correct.

![cuba-02-connection-properties](images/cuba-02-connection-properties.png)

#### 3. Model generation

Select **Generate model**

In this section we will generate a data model (entities) based on the database structure with a simple user interface for data manipulation to build a backbone of the future CUBA application.

**1.** Switch to the **DATA MODEL** tab and click the **Generate model** link.

![cuba-03-generate-model-01](images/cuba-03-generate-model-01.png)

**2.** CUBA Studio will ask you to update the database in order to create new tables required for the generic platform functionality, such as security management, audit, dynamic attributes and so on. Confirm the update by clicking **Update database** button.

Allow CUBA studio to create service tables in the DB.

![cuba-04-update-db](images/cuba-04-update-db.png)

**3.** Now, let's configure the migration tool. Click the **Settings** button on the top panel to configure the global mapping option

![migration-tool-settings](images/migration-tool-settings.png)

**4.** In our MS SQL database there is a field named `SSMA_TimeStamp` that SSMA tool added to all tables. This field is needed to the data migration purposes only (if we would have to migrate data from the Northwind Access DB once again), but we don't want to see this service column be visible in our CUBA application. So, let's exclude it from the mapping for **ALL** tables.

![migration-ssma-timestamp-excluding](images/migration-ssma-timestamp-excluding.png)

**5.** The next step is to select what tables we want to be imported to our CUBA app. Since we want to be able access from Java to all database entities (tables) programmatically, let's click **Show tables** then **Select all** and go to the next wizard page.

![migration-select-tables](images/migration-select-tables.png)

![cuba-05-select-all-tables](images/cuba-05-select-all-tables.png)

**6.** On this step we can review the mapping scheme and disable fields import if we don't need them in the CUBA app. However, in the Northwind's case we don't need to disable any other fields at this step.

![cuba-05-review-tables-to-import-01](images/cuba-05-review-tables-to-import-01.png)

**7.** Besides that, at this stage, we can make a fine grained mapping tune on the level of separate entities and their fields. For example, by a convention all entities in CUBA should be named in singular form, mainly because Studio auto-generates default strings used in the User Interface: for example in menu items and screen names. So, we should modify entities to be called in the singular form (if you haven't renamed this tables in the Access database on the previous steps):

* CUSTOMERS
* EMPLOYEES
* INVENTORY_TRANSACTIONS
* INVENTORY_TRANSACTION_TYPES
* INVOICES
* ORDERS
* ORDER_DETAILS
* PRIVILEGES_
* PRODUCTS
* PURCHASE_ORDERS
* PURCHASE_ORDER_DETAILS
* SALES_REPORTS
* SHIPPERS
* STRINGS _(let's name entity class as a NwString)_
* SUPPLIERS

 Select the table - click the **Edit mapping** button - Edit the class name to a singular form - Click **OK**

![migration-correcting-class-names](images/migration-correcting-class-names.png)

**8.** Another thing we can adjust at this stage is **Instance Name** - this is a string representation of an entity (record), that will be displayed in UI, for example, in a table cell or a dropdown list. Select the **PRODUCTS** table - click **Edit mapping** - select the **PRODUCT_NAME** field in the **Instance name** column combobox - **OK**.

![migration-set-entity-name](images/migration-set-entity-name.png)

**9.** We can repeat this for all desired tables. Otherwise, we will be able to modify everything later on, so no worries if we have forgotten anything or did anything wrong. Click **Next**.

**10.** At this stage we can automatically generate CRUD screens for the entities to be able to manipulate with data. Currently CUBA offers the following standard screen templates:

* **None** means that no UI screens wil be generated for the entity;
* **Browser** is a screen for viewing a list of records from a database, it includes data filter and supports paging by default;
* **Editor** is a screen for viewing or editing an individual record;
* **Browser and Editor** just means that both screens will be generated;
* **Single screen** embeds editor in a browser screen, so you see a list of records on the left and details of the selected record on the right.

_Note: Studio supports custom screen templates. These custom screens can be created later in Studio IDE or manually. It is also worth mentioning that you can modify any generated screen later in Studio and IDE._

Configure screens in the following way and click **Next**.

![cuba-06-ui-screens-to-create](images/cuba-06-ui-screens-to-create.png)

**11.** Click **Run all scripts** and wait until entity classes, CRUD screens will be generates and update scripts will be run.

![cuba-07-run-all-scripts](images/cuba-07-run-all-scripts.png)

From this stage we can already see the working application with auto-generated standard UI.

However, there are couple more easy steps to be done to make the application looking better.

[next →](Polishing-CUBA-application)
