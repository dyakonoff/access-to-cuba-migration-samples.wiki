## Generating CUBA applicatoion from database

This is a guide of how to generate a new CUBA application from the given DB in MS SQL.

#### 1. Create a new project with CUBA studio

![cuba-01-new-project](images/cuba-01-new-project.png)

#### 2. Set up DB connection parameters

You need to specify connection parameters for your MS SQL database. Please note, that MS SQL server should allow TCP/IP connection and have SQL Server Authentication (login and password) enabled.

Enable the **SQL Server and Windows Authentication** mode and **_sa_** user to login as it is shown [here](https://msdn.microsoft.com/en-us/library/ms188670.aspx). Remember the password for **_sa_**, it will be used for connecting to the database from our CUBA application

![mssql-01-configuration](images/mssql-01-configuration.png)

![mssql-network-configuration](images/mssql-network-configuration.png)

![cuba-02-connection-properties](images/cuba-02-connection-properties.png)

#### 3. Model generation

Select **Generate model**

![cuba-03-generate-model-01](images/cuba-03-generate-model-01.png)

Allow CUBA studio to create service tables in the DB.

![cuba-04-update-db](images/cuba-04-update-db.png)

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
