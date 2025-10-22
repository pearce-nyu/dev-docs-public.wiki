This wiki provides documentation for setting up a PEaRCE database (DB) instance using Google Cloud Platform (GCP). 

The documentation here is based on a DB implementation at New York University (NYU). For questions regarding this documentation, please contact Dr. Francisco Castro at [francisco.castro@nyu.edu](mailto:francisco.castro@nyu.edu)

***

# Set up a GCP Instance

The first step to creating a PEaRCE DB instance is to create a GCP instance. Through this GCP instance, you will use the [Google Cloud SQL](https://cloud.google.com/sql) service to setup a [PostgreSQL](https://www.postgresql.org/) DB instance. 

Contact your institutional IT team to setup your GCP instance. Depending on the infrastructure and security requirements of your institution, your IT team will typically request for the following: 
1. A _project name_ for your GCP instance
1. Billing information for charging GCP instance costs (e.g., ChartField accounts)
1. Documentation and information on your DB (e.g., tables, data types, access control) for determining security risks and strategies


# Set up a Cloud SQL Instance

Once your GCP instance has been created (see [Set up a GCP Instance](https://github.com/pearce-nyu/dev-docs-public/wiki/PEaRCE-GCP-Database-Setup/#set-up-a-gcp-instance) above), you will be able to set up your Cloud SQL instance, which will house your PEaRCE PostgreSQL DB instance. 

The database should be set up for public access with the production PEaRCE IP addresses whitelisted as being able to connect. All other connections will be blocked.


# PEaRCE Initialization

In order to set up the database initial configuration, an IP address needs to be whitelisted temporarily to allow for the PEaRCE team to perform this setup. Once whitelisted, the connection information for the database is loaded into the `settings.py` file of the most recent PEaRCE Python Django instance hosted on that IP address. The following three commands populates the default schema and values into the GCP instance
1. `python manage.py migrate`
2. `python manage.py loaddata predefined_tables/Role.json`
3. `python manage.py loaddata predefined_tables/ScenarioState.json`

Once the default schema and tables are configured, a system admin account is created, specifically for Francisco Castro. A SQL script is run from DBeaver to create the admin and guest accounts.


# Production PEaRCE Site Integration

Once the database is setup correctly, it needs to be connected with the production [pearce-sim.org](https://pearce-sim.org/) application. Organization connections and configuration are managed by a configuration manager microservice that is hosted within the [University of Massachusetts, Amherst](https://www.umass.edu/) IT infrastructure. When the NYU database connection string is provided to the configuration service, the production PEaRCE backend service hosted in AWS is restarted.

At this point the updated configuration is loaded into the production application and the NYU portal will now appear on the [pearce-sim.org](https://pearce-sim.org/) site. Further data management and database enrichment will be handled by the system administrator of PEaRCE at NYU (currently Francisco Castro) through the user interface.


# Maintenance

As the production PEaRCE application grows, changes will be released fairly regularly. With each release, a detailed set of release notes will be provided to the NYU IT team. Certain releases will involve database changes. This will require temporary whitelisting of outside connections from the PEaRCE team to apply these migrations when the release is performed. 

This coordination will be made with the current system administrator Francisco Castro to ensure database integrity.