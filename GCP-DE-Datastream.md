## Datastream: PostgreSQL Replication to BigQuery

### Overview
organizations need to quickly and easily make decisions based on real-time data. Datastream for BigQuery features seamless replication from operational database sources such as AlloyDB, MySQL, PostgreSQL, and Oracle, directly into BigQuery, Google Cloud's serverless data warehouse. With a serverless, auto-scaling architecture, Datastream allows you to easily set up an ELT (Extract, Load, Transform) pipeline for low-latency data replication enabling real-time insights.
 

# Datastream to Load data from CloudSQL to BigQuery
*   Prepare a Cloud SQL for PostgreSQL instance using the Google Cloud Console
*   Import data into the Cloud SQL instance
*   Create a Datastream connection profile for the PostgreSQL database
*   Create a Datastream connection profile for the BigQuery destination
*   Create a Datastream stream and start replication
*   Validate that the existing data and changes are replicated correctly into BigQuery


** gcloud auth list
** gcloud config list project


## Task 1. Create a database for replication
## Task 2. Create the Datastream resources and start replication
## Task 3. View the data in BigQuery
## Task 4. Check that changes in the source are replicated to BigQuery


### Task 1. Create a database for replication
Create the Cloud SQL database
    **command to enable the Cloud SQL API:
    gcloud services enable sqladmin.googleapis.com

    **command to create a Cloud SQL for PostgreSQL database instance:
    POSTGRES_INSTANCE=postgres-db
    DATASTREAM_IPS=35.247.10.221,35.233.208.195,34.82.253.59,35.247.95.52,34.82.254.46
    gcloud sql instances create ${POSTGRES_INSTANCE} \
        --database-version=POSTGRES_14 \
        --cpu=2 --memory=10GB \
        --authorized-networks=${DATASTREAM_IPS} \
        --region=us-west1 \
        --root-password pwd \
        --database-flags=cloudsql.logical_decoding=on
        

Populate the database with sample data
    #connect
    gcloud sql connect postgres-db --user=postgres

    #SQL command to create a sample schema and table:

    CREATE SCHEMA IF NOT EXISTS test;

    CREATE TABLE IF NOT EXISTS test.example_table (
    id  SERIAL PRIMARY KEY,
    text_col VARCHAR(50),
    int_col INT,
    date_col TIMESTAMP
    );

    ALTER TABLE test.example_table REPLICA IDENTITY DEFAULT; 

    INSERT INTO test.example_table (text_col, int_col, date_col) VALUES
    ('hello', 0, '2020-01-01 00:00:00'),
    ('goodbye', 1, NULL),
    ('name', -987, NOW()),
    ('other', 2786, '2021-01-01 00:00:00');

Configure the database for replication
    *SQL command to create a publication and a replication slot:
    CREATE PUBLICATION test_publication FOR ALL TABLES;

    ALTER USER POSTGRES WITH REPLICATION;

    SELECT PG_CREATE_LOGICAL_REPLICATION_SLOT('test_replication', 'pgoutput');

### Task 2. Create the Datastream resources and start replication
    **Create the Datastream connection profiles and stream
    * From the Navigation menu, click on View All Products under Analytics select Datastream
    * Click Enable to enable the Datastream API.

Create connection profiles
    *PostgreSQL connection profile
        In the Cloud console, navigate to the Connection Profiles tab and click Create Profile.

        Select the PostgreSQL connection profile type.

        For connection profile name type postgres-cp.

        Enter the database connection details:

            Region: us-west1
            The IP and port of the Cloud SQL instance created earlier (Task 1)
                To find the IP address of your Cloud SQL instance:
                    From the Navigation menu, click on Cloud SQL.
                    On the Cloud SQL page, locate your PostgreSQL instance named postgres-db.
                    Copy the public IP address of the instance.
                Username: postgres
                For password select Enter password manually and type pwd
                Database: postgres
                Click Continue.

        For Encryption type, select None.

        Select the IP allowlisting connectivity method, and click Continue.

        Click RUN TEST to make sure that Datastream can reach the database.

        Click Create.

    *BigQuery connection profile
        In the Cloud console, navigate to the Connection Profiles tab and click Create Profile.
        Select the BigQuery connection profile type.
        For connection profile name type bigquery-cp.
        Region us-west1
        Click Create.

    *Create stream

        In the Cloud console, navigate to the Streams tab and click Create stream.

        Define the stream details
            For connection stream name type test-stream.
            Region us-west1
            Select PostgreSQL as the source type
            Select BigQuery as destination type
            Click Continue.

        Define and test the source
            Select the postgres-cp connection profile created in the previous step.
            [Optional] Test connectivity by clicking Run Test
            Click Continue.
        Configure the source
            Specify the replication slot name as test_replication.
            Specify the publication name as test_publication.
            Select the test schema for replication.
            Click Continue.
        Define the destination
            Select the bigquery-cp connection profile created in the previous step, then click Continue.

        Configure the destination
            Choose Region and select us-west1 as the BigQuery dataset location.
            Set the staleness limit to 0 seconds.
            Click Continue.
        Review and create the stream
            Finally, validate the stream details by clicking Run Validation. Once validation completes successfully, click Create & Start then confirm Create & Start.


### Task 3. View the data in BigQuery
see the data replicating into the BigQuery dataset.

    * In the Google Cloud console, from the Navigation menu go to BigQuery. For the pop-up click Done.
    * In the BigQuery Studio explorer, expand the project node to see the list of datasets.
    * Expand the test dataset node.
    * Click on the example_table table.
    * Click on the Preview tab to see the data in BigQuery.
    * "There is no data to display" on the preview tab, you can verify the data using the following command.
    SELECT * FROM test.example_table ORDER BY id;

### Task 4. Check that changes in the source are replicated to BigQuery

    gcloud sql connect postgres-db --user=postgres

    #SQL commands to make some changes to the data: -- in cloudsql
    INSERT INTO test.example_table (text_col, int_col, date_col) VALUES
    ('abc', 0, '2022-10-01 00:00:00'),
    ('def', 1, NULL),
    ('ghi', -987, NOW());

    UPDATE test.example_table SET int_col=int_col*2; 

    DELETE FROM test.example_table WHERE text_col = 'abc';

    #BigQuery SQL workspace and run the following query to see the changes in BigQuery:
    SELECT * FROM test.example_table ORDER BY id;


