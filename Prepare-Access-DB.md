## Convert tables, fields and indexes names

To smooth database migration with SSMA tool and making Java and SQL code in CUBA application cleaner it's better to remove all non-alphanumerical symbols and underscore from the names of MS Access tables, fields and indexes. 
Although it's possible to do this manually, [this VBA script](https://github.com/dyakonoff/access-to-cuba-migration-samples/tree/master/vba) would streamline the process significantly.

Follow the next steps to get the result:

#### 1. Download VBA script

Download [the VBA script](https://github.com/dyakonoff/access-to-cuba-migration-samples/tree/master/vba) and save it locally.

#### 2. Create new northwind DB

Create new northwind database for our testing purposes out of the template that comes with MS Access.
*(you can skip this step if you have another db that want to convert)*

![Access-01-create-northwind-db](images/Access-01-create-northwind-db.png)

#### 3. Load VBA script to Access and run it

1. Open the database you want to convert with MS Access *(for example the `northwind.accdb` you have created on the previous step)*.
1. Open VBA editor.
    * If you don't have it, run MS Office installation tool and check VBA for installation. However, most of us should have VBA editor installed already, since this is a default option).
1. Import VBA script you have downloaded before.
1. Run this script.

![Access-03-opening-vb-editor](images/Access-03-opening-vb-editor.png)

![Access-04-importing-vba-script-1](images/Access-04-importing-vba-script-1.png)

![Access-05-run-migration](images/Access-05-run-migration.png)

![Access-06-migration-result-1](images/Access-06-migration-result-1.png)

#### 4. Check results

Manually check that migration was completed properly.

![Access-07-migration-result-2](images/Access-07-migration-result-2.png)

Now we can run a SSMA DB conversion wizard. But don’t forget to close the database in MS Access first!

[next →](Configuring-MS-SQL-Express)