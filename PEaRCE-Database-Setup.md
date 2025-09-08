# Overview
_Last update: 08 September 2025_ from the [PEaRCE Development Repository](https://github.com/hconboy/PEaRCE/tree/ethisim-dev/database)

In order to properly configure your organization's version of PEaRCE a local postgres database must be installed correctly to connect to the AWS service. These instructions allow for an easy way to properly configure your local postgres instance.

Here is conceptually what is being done:
1. Create a PEaRCE database administrator account in postgres (with username pearce
and password DATABASE_PASSWORD, see below).
2. Create the PEaRCE database (also named pearce) with the database administrator 
account and add the necessary tables.
- [Data Dictionary with Schema](https://docs.google.com/document/d/1jhtgmitIBZ_2tFM-UxJR5OI293pJN-MxItwSoGm-83Y/edit?usp=drive_link)
3. Create a PEaRCE system administrator account in PEaRCE (with username pearce_id,
see below). After setting the password, will be able to create new users, courses, scenarios, and scenario deployments.
4. Create a guest user account to allow for guest access. 

# Setup
- Docker: Whatever system you plan on installing the pearce database on must have docker. Docker is used to easily create and manage the postgres database. Please refer to docker's website for help on how to properly setup at https://www.docker.com/get-started/.
- .env File: Certain parts of the configuration will require input from an .env file in the database folder. The .env file requires you to define the database password (DATABASE_PASSWORD), host (DATABASE_HOST), and port (DATABASE_PORT). The database password will be the database administrator password to access the created database. The default port for postgres is 5432 but if another container or application is using that port you can change it to whatever is preferred. 
- create_admin.sql: This file creates the pearce admin account in the database once it is setup. It will require some fields to be filled out before creating the database to ensure the admin account has the correct credentials. The top three lines have the variables _pearce_id, _pearce_name and _pearce_email defined. Please change each of these to reflect the id, name and email of the admin account that we want to create.

# Installation

## Database Creation
The docker-compose.yml file has all the configuration to create everything once the setup has been complete. To run this you will want to run the following command: `docker-compose up --build -d`

If you would like to shut the database down you can run `docker-compose down`. If you intend to remove all the saved database changes you can run `docker-compose down --volumes`

## Database Restore
For situations where it is desired to create a pearce database from a backup file, a different docker-compose file has been created called docker-compose-restore.yml. The backup sql file will need to replace the empty backup.sql file in this folder.

In order to run the docker setup initially, run the following command:
- `docker compose -f docker-compose-restore.yml up --build -d`
To stop the database from running execute:
- `docker-compose down`
To restart the container after initial setup is complete, run the following:
- `docker compose -f docker-compose-restore.yml up db --build -d`

## Database SSL Setup
Setting up the database with ssl is highly recommended. Unfortunately it is not nearly as turnkey as having the database with unencrypted connections. A `docker-compose-ssl.yml` file can be used to setup the a dockerized pearce database with ssl turned on. In order to do this you will need the following in the ssl folder in this directory:
- Certificate Files (ssl/certs): Both of these files will need to be manually moved into this folder
1) server.pem: this is the main certificate file which holds the public key. It can alternatively have a .crt extension
2) server.key: this is the private key file. This will need to be manually moved into this folder
- Configuration Files (ssl/conf):
1) postgresql.conf: Required configuration settings are already provided but feel free to add more for additional parameters to your database setup

In order to run the docker setup, run the following command:
- `docker compose -f docker-compose-ssl.yml up --build -d`
To stop the database from running execute
- `docker compose down`
To restart the container after the initial setup is complete, run the following:
- `docker compose -f docker-compose-restore.yml up db --build -d`

Once the database is running you will want to confirm that SSL is on by running the following commands:
- `docker exec -it mypostgres psql -U pearce -d pearce -h localhost -p 5432` [ Enter password if prompted ]
- `SHOW ssl;`
The prior commands should display ON if ssl is enabled and OFF if not