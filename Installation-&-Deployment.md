# Installation requirement

This toolkit has been developed with Angular2 framework, using a NodeJS server and an Oracle database schema.
* Application Server
  - [NodeJS](https://nodejs.org/en/) is the application server used, it can be installed on a Windows or UNIX/LINUX server

* Application Client
  - Client is developed through the [https://code.angularjs.org/1.6.4/docs/tutorial](AngularJS) platform, npm installation is required.

* Oracle database
 - Oracle 11/12G schema is required

# Developer recommendation
## Installing Dependencies
Before you can build ICR solution, you must install and configure the following dependencies on your machine:

* Git: The Github Guide to Installing Git is a good source of information.

* Node.js v6.x (LTS): We use Node to generate the documentation, run a development web server, run tests, and generate distributable files. Depending on your system, you can install Node either from source or as a pre-packaged bundle.

* NPM: We use npm to install our Node.js module dependencies. There are detailed installation instructions available at [https://www.npmjs.com/get-npm](https://www.npmjs.com/get-npm).

* Java: We minify JavaScript using our Closure Tools jar. Make sure you have Java (version 7 or higher) installed and included in your PATH variable.

* Visual Studio Code: As a project editor tool, accessible for download at https://code.visualstudio.com/download.

# Application deployment
Once you cloned the source code repository, you will need to install the database.

## Database schema installation
Install the database dump in the [Database dump folder](https://github.com/benamrou/controlRoom/tree/master/deployment/database). Reminder on the process for database dump import

1. Create the user:
`create user <username> identified by <password> default tablespace <tablespacename> quota unlimited on <tablespacename>;`
2. Grant the rights:
`grant connect, create session, imp_full_database to <username>;`
3. Start the import with imp:
`imp <username>/<password>@<hostname> file=<filename>.dmp log=<filename>.log full=y;`

## Application server configuration
TO-DO (documentation coming soon) - Configure link Application Server - Database 

## Application client configuration
TO-DO (documentation coming soon) - Configure link Application Client - Application Server