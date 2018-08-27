## MS Access to CUBA migration, step-by-step guide

This tutorial provides a step by step guide, explaining how you can migrate your MS Access application to [CUBA Platform](https://www.cuba-platform.com/) with minimum efforts.

[CUBA Platform](https://www.cuba-platform.com/) is a RAD tool and an open source high-level full-stack Java framework built with the intention of making enterprise applications development faster and easier. It was built to free programmers from doing chore tasks they have to do on every new project like: Spring configuring, logging, access control, audit, BI integration, REST endpoints, reports, diagrams support, search and many more.. Besides that it offers visual editing and code generation for UI screens, entity classes, middleware beans, DDL and gradle scripts, deployment, DB connections management etc, etc..

As for migration, CUBA Platform offers a migration tool right out of the box. It comes as a part of [CUBA Studio](https://www.cuba-platform.com/development-tools#cubastudio) - an IDE that accompanies the framework. The migration tool can create an entire application supporting CRUD operations over your data model just out of the given DB tables. The generated application has Java entity classes and browse/edit screens for all the domain objects stored in the DB. Although you’d still have to move over the reports, custom queries and custom UI forms from MS Access manually, you’d get the initial CUBA application with a rich set of capabilities coming with the platform and extendible core architecture developed in less than 10-15 minutes.

CUBA platform is not just a no-code or a low-code platform that hides everything under the hood and gives you only limited capabilities to modify the behavior or look and feel of the generated application. CUBA application is a regular Java application that uses well known libraries and technologies like Spring, Eclipselink, Vaadin plus the CUBA Platform framework itself to get complex things done simple. Besides the comfort of a RAD approach you, as a developer, get the mighty Java ecosystem supporting all your ideas and not putting you into the Procrustean bed of just one technology so seasoned Java developers could get benefits out of their skills as well as Java-rookies could get huge support from the platform, RAD IDE and smooth learning curve.

## Migration steps

As the result, most routine operations will be handled by CUBA Studio. However, business logic along with specific screens design will be transferred to the new application manually.

1. [Northwind Application overview](Northwind-Application-Overview)
1. [Prepare MS Access DB for migration](Prepare-Access-DB)
1. [Configuring MS SQL Express Server](Configuring-MS-SQL-Express)
1. [Migrating Access database to MS SQL with SSMA tool](Migrating-DB-with-SSMA)
1. [Generating CUBA application](Generating-CUBA-Application)
1. [First launch](First-launch)
1. [Updating application's look and feel](Updating-application's-look-and-feel)
1. [Further development](Further-development)


## Next steps

Next steps to make the full functional CUBA application that could replace MS Access one are:

1. Manually add SQL views (aka MS Access queries) that haven't been converted automatically by SSMA.
1. Generate reports.
1. Add business-logic required to the new CUBA application.
1. Edit auto-generated UI screens in CUBA application.

[next →](Northwind-Application-Overview)
