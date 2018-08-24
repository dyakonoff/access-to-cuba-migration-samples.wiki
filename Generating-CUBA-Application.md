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

Select the tables that need to be imported to  the CUBA application.

![cuba-05-select-all-tables](images/cuba-05-select-all-tables.png)

Review the mapping scheme and disable fieds import if you don't need them in the CUBA app. *Good examples are `"SSMA_Timestamp"` service columns that SSNA creates during database migration by default.*

![cuba-05-review-tables-to-import-01](images/cuba-05-review-tables-to-import-01.png)

Select what general  UI screens need to be generated.

![cuba-06-ui-screens-to-create](images/cuba-06-ui-screens-to-create.png)

Run the scripts.

![cuba-07-run-all-scripts](images/cuba-07-run-all-scripts.png)

#### 4. Set name patterns for entities generated

![cuba-08-set-entity-names](images/cuba-08-set-entity-names.png)

#### 5. Edit main menu entries

![cuba-09-update-web-menu](images/cuba-09-update-web-menu.png)

#### 6. Run application and see how it works

![cuba-10-cuba-app-running](images/cuba-10-cuba-app-running.png)
