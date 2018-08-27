## Steps to migrate database with SSMA for Access

This page covers the steps of migrating MS Access database to MS SQL server for further building a CUBA-platform application with this migrated db.

#### 1. Download and install SSMA

SQL Server Migration Assistant for Access (SSMA) could be downloaded from [here](https://www.microsoft.com/en-us/download/details.aspx?id=54255).

#### 2. Configure SSMA

1. Select **Tools -> Default Project Settings** menu item.
1. Set **Migration Target Version** to **SQL Server 2017** (or other appropriate version that you'll use for further conversions).
1. Go to **Type Mapping** section.
1. Change default type mapping for `byte` type from `tinyint` to `int`.

![Configuring SSMA](images/ssma-configure-default-project.png)

#### 3. Start Migration wizard

![Start migratino wizard](images/ssma-start-wizard.png)

#### 4. Select SSMA Project Name

Select SSMA project name and location. This is where it will be saved to. Set **Migrate to** to an appropriate value.

![Choose SSMA Project name](images/ssma-select-project-name.png)

#### 5. Select Access DB to migrate

Select MS Access database that was prepared with [Access2Cuba.vba](https://github.com/dyakonoff/access-to-cuba-migration-samples/tree/master/vba) script.

![Select Access DB name to migrate](images/ssma-access-db-name.png)

#### 6. Select DB Objects to Migrate

Only tables need to be selected for migration. This is a default option.

![Select objects to migrate](images/ssma-select-objects.png)

#### 7. Connect to MS SQL Server

Select MS SQL Server connection options. Allow wizard to create a new database if needed.

![MS SQL Server connection options](images/ssma-mssql-connection-options.png)

#### 8. Do not link tables

Do not check **Link Tables** checkbox.

#### 9. Choose tables to migrate

After SSMA has loaded Access DB metainformation, select all tables to be copied from MS Access DB to the new MS SQL Server DB.

![Select all tables to migrate](images/ssma-select-all-tables-to-migrate.png)

#### 10. Do migration

Allow SSMA to finish migration process and check the results.
There are might be some errors and warnings during migration. So, review them. 

Please note that MS SQL doesn't support MS Access `Attachment` field type.
If we have to save images and files into CUBA entities, then `FileDescriptor [sys$FileDescriptor]` type could be added to the tables later manually.

![Review results](images/ssma-conversion-finished.png)

![Review results](images/ssma-review-results-1.png)

#### 11. Migration is completed

![Review results](images/ssma-review-results-2.png)

[next →](Generating-CUBA-Application)
