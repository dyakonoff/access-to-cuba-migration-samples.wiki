## MS Access Northwind database

Let's have a short overview of the “victim” application we are going migrate. We have picked famous **Northwind** project that is accessible from Microsoft as a sample MS Access database for more than two decades already. Nowadays, the easiest way to get it is to create it from a template that comes with MS Access.

![Access-01-create-northwind-db](images/Access-01-create-northwind-db.png)

Northwind DB is quite complex _(for an example)_ MS Access application that consist of 20 tables, 27 views (queries in MS Access terms), 34 forms, 15 reports and 8 VBA modules and it demonstrates most features of the MS Access app. Northwind's database tables forms makes the next structure:

![northwind-db-structure](images/northwind-db-structure.png)

Let's have a look at the user interface of the Northwind application, taking one browsing grid and one input form as an example.

![northwind-access-app](images/northwind-access-app.png)

The application has a classic layout for MS Access: the navigation panel on the left and browsing/input forms and reports on the right.

If you are curious about how to migrate the MS Access app yourself follow the guide or simply download the result from [here](https://github.com/dyakonoff/access-to-cuba-migration-samples/tree/master/northwind4cuba).

[next →](Prepare-Access-DB)