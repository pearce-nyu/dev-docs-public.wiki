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