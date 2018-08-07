# Steps to migrate database with SSMA for Access

This page covers the steps of migrating MS Avvess database to MS SQL server for further building a CUBA-platform application with this migrated db.

### 1. Download and install SSMA

SQL Server Migration Assistant for Access (SSMA) could be downloaded from [here](https://www.microsoft.com/en-us/download/details.aspx?id=54255)

### 2. Configure SSMA 

1. Select **Tools -> Default Project Settings** menu item.
1. Set **Migration Target Version** to **SQL Server 2017** (or other appropriate version that you'll use for further conversions).
1. Go to **Type Mapping** section.
1. Change default type mapping for `byte` type from `tinyint` to `int`.

![Configuring SSMA](https://github.com/dyakonoff/access-to-cuba-migration-samples/blob/master/resources/ssma-configure-default-project.png)