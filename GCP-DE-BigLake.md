## BigLake

BigLake is a unified storage engine that simplifies data access for data warehouses and lakes by providing uniform fine-grained access control across multi-cloud storage and open formats.

BigLake extends BigQuery's fine-grained row- and column-level security to tables on data resident object stores such as Amazon S3, Azure Data Lake Storage Gen2, and Google Cloud Storage. BigLake decouples access to the table from the underlying cloud storage data through access delegation. This feature helps you to securely grant row- and column-level access to users and pipelines in your organization without providing them full access to the table.

After you create a BigLake table, you can query it like other BigQuery tables. BigQuery enforces row- and column-level access controls, and every user sees only the slice of data that they are authorized to see. Governance policies are enforced on all access to the data through BigQuery APIs. For example, the BigQuery Storage API lets users access authorized data using open source query engines such as Apache Spark, as the following diagram shows:

![alt text](bigquery_arch.png)


Tasks:
* Task 1. Create a connection resource
* Task 2. Set up access to a Cloud Storage data lake
* Task 3. Create a BigLake table
* Task 4. Query a BigLake table through BigQuery
* Task 5. Set up access control policies
* Task 6. Upgrade external tables to BigLake tables


Task 1. Create a connection resource
    BigLake tables access Google Cloud Storage data using a connection resource. A connection resource can be associated with a single table or an arbitrary group of tables in the project.

        * From the Navigation Menu, go to BigQuery > Studio. Click Done.

        * To create a connection, click + Add data, and then use the search bar for data sources to search for Vertex AI. Click on the result for Vertex AI.

        * In the Access external data in place, select BigQuery Federation.

        * In the Connection type list, select Vertex AI remote models, remote functions and BigLake (Cloud Resource).

        * In the Connection ID field, type my-connection.

        * For Location type, choose Multi-region and select US (multiple regions in United States) from dropdown.

        * Click Create connection.

        * To view your connection information, select the connection in the navigation menu.

        * In the Connection info section, copy the Service Account ID. You will need this in the following section.

Task 2. Set up access to a Cloud Storage data lake

    In this section, you will give the new connection resource read-only access to the Cloud Storage data lake so that BigQuery can access Cloud Storage files on behalf of users. We recommend that you grant the connection resource service account the Storage Object Viewer IAM role, which lets the service account access Cloud Storage buckets.

        From the Navigation Menu, go to IAM & Admin > IAM.

        Click +Grant access.

        In the New principals field, enter the service account ID that you copied earlier.

        In the Select a role field, select Cloud Storage, and then select Storage Object Viewer.

        add principals dialogue box

        Click Save.

Task 3. Create a BigLake table

Create a dataset
    Navigate back to BigQuery > Studio.

    Click the three dots next to your project name and select Create dataset.

    For the Dataset ID, type demo_dataset.

    For Location type, choose Multi-region and select US (multiple regions in United States) from dropdown.

    Leave the rest of the fields as default and click Create dataset.

    Now that you have a dataset created, you can copy an existing dataset from Cloud Storage into BigQuery.

Create the table
    Click three dots next to demo_dataset, then choose Create table.
    create-table-1

    For Create table from, select Google Cloud Storage from the dropdown.

    Click Browse to select the dataset. Navigate to the bucket named qwiklabs-gcp-03-23717afa39a1 and then click customer.csv file to import it into BigQuery, and click Select.

    For Destination, verify your lab project has been selected and you're using the demo_dataset.

    For the table name, type biglake_table.

    Set the table type to External Table.

    Select the box to Create a BigLake table using a Cloud Resource connection.

    Verify that your connection ID us.my-connection is selected. Your configuration should resemble the following:

    destination table

    For Schema, enable Edit as text and copy and paste the following schema into the text box:

        [
        {
            "name": "customer_id",
            "type": "INTEGER",
            "mode": "REQUIRED"
        },
        {
            "name": "first_name",
            "type": "STRING",
            "mode": "REQUIRED"
        },
        {
            "name": "last_name",
            "type": "STRING",
            "mode": "REQUIRED"
        },
        {
            "name": "company",
            "type": "STRING",
            "mode": "NULLABLE"
        },
        {
            "name": "address",
            "type": "STRING",
            "mode": "NULLABLE"
        },
        {
            "name": "city",
            "type": "STRING",
            "mode": "NULLABLE"
        },
        {
            "name": "state",
            "type": "STRING",
            "mode": "NULLABLE"
        },
        {
            "name": "country",
            "type": "STRING",
            "mode": "NULLABLE"
        },
        {
            "name": "postal_code",
            "type": "STRING",
            "mode": "NULLABLE"
        },
        {
            "name": "phone",
            "type": "STRING",
            "mode": "NULLABLE"
        },
        {
            "name": "fax",
            "type": "STRING",
            "mode": "NULLABLE"
        },
        {
            "name": "email",
            "type": "STRING",
            "mode": "REQUIRED"
        },
        {
            "name": "support_rep_id",
            "type": "INTEGER",
            "mode": "NULLABLE"
        }
        ]


        Click Create Table.


Task 4. Query a BigLake table through BigQuery

    Click on the biglake_table from demo_dataset.

    From the biglake_table preview toolbar, click Query.

    Run the following to query the BigLake table through the BigQuery Editor:

    SELECT * FROM `qwiklabs-gcp-03-23717afa39a1.demo_dataset.biglake_table`

    Click Run.

    Verify you can see all of the columns and data in the resulting table.

Task 5. Set up access control policies

    Once a BigLake table has been created, it can be managed in a similar fashion to BigQuery tables. To create access control policies for BigLake tables, you'll first create a taxonomy of policy tags in BigQuery. Then, apply the policy tags to the sensitive rows or columns. In this section, you will create a column level policy. For directions on setting up row-level security, see the row-level security guide.

    For these purposes, a BigQuery taxonomy named biglake-taxonomy-hxk7g and an associated policy tag named biglake-policy has been created for you.

    Add policy tags to columns
    You will now use the policy tag you created to restrict access to certain columns within the BigQuery table. For this example, you will restrict access to sensitive information such as address, postal code, and phone number.

    From the Navigation Menu, go to BigQuery > Studio.

    Navigate to demo-dataset > biglake_table and click the table to open the table schema page.

    Click Edit schema.

    Check the boxes next to the address, postal_code, and phone fields.

    Click Add policy tag.

    Click biglake-taxonomy-hxk7g to expand it to select biglake-policy.

    add policy tag to columns

    Click Select.

    Your columns should now have the policy tags attached to them.

    attached policy tags

    Click Save.

    Verify your table schema now resembles the following.

Verify the column level security
    Open the query editor for the biglake_table.

    Run the following to query the BigLake table through the BigQuery Editor:

    SELECT * FROM `qwiklabs-gcp-03-23717afa39a1.demo_dataset.biglake_table`
    
    Click Run.

    You should receive an error access denied error:

    Now, run the following query, omitting the columns you don't have access to:

    SELECT *  EXCEPT(address, phone, postal_code)
        FROM `qwiklabs-gcp-03-23717afa39a1.demo_dataset.biglake_table`

Task 6. Upgrade external tables to BigLake tables

    You can upgrade existing tables to BigLake tables by associating the existing table to a cloud resource connection. For a complete list of flags and arguments, see bq update and bq mkdef.

    Create the external table
        Click three dots next to demo_dataset, then choose Create table.

        For Create table from, choose Google Cloud Storage from the dropdown.

        Click Browse to select the dataset. Navigate to the bucket named qwiklabs-gcp-03-23717afa39a1 and then click invoice.csv file to import it into BigQuery, and click Select.

        For Destination, verify your lab project has been selected and you're using the demo_dataset.

        For the table name, use external_table.

        Set the table type to External Table.

        For Schema, enable Edit as text and copy and paste the following schema into the text box:

        [
            {
                "name": "invoice_id",
                "type": "INTEGER",
                "mode": "REQUIRED"
            },
            {
                "name": "customer_id",
                "type": "INTEGER",
                "mode": "REQUIRED"
            },
            {
                "name": "invoice_date",
                "type": "TIMESTAMP",
                "mode": "REQUIRED"
            },
            {
                "name": "billing_address",
                "type": "STRING",
                "mode": "NULLABLE"
            },
            {
                "name": "billing_city",
                "type": "STRING",
                "mode": "NULLABLE"
            },
            {
                "name": "billing_state",
                "type": "STRING",
                "mode": "NULLABLE"
            },
            {
                "name": "billing_country",
                "type": "STRING",
                "mode": "NULLABLE"
            },
            {
                "name": "billing_postal_code",
                "type": "STRING",
                "mode": "NULLABLE"
            },
            {
                "name": "total",
                "type": "NUMERIC",
                "mode": "REQUIRED"
            }
        ]

        Click Create Table.


    Update external table to Biglake table

    Open a new Cloud Shell window and run the following command to generate a new external table definition that specifies the connection to use:

        export PROJECT_ID=$(gcloud config get-value project)
        bq mkdef \
        --autodetect \
        --connection_id=$PROJECT_ID.US.my-connection \
        --source_format=CSV \
        "gs://$PROJECT_ID/invoice.csv" > /tmp/tabledef.json


    Verify your table definition has been created:
        cat /tmp/tabledef.json

    Get the schema from your table:
        bq show --schema --format=prettyjson  demo_dataset.external_table > /tmp/schema

    Update the table using the new external table definition:
        bq update --external_table_definition=/tmp/tabledef.json --schema=/tmp/schema demo_dataset.external_table


    Verify the updated table
        From the Navigation Menu, go to BigQuery > Studio.

        Navigate to demo-dataset > and click external_table.

        Open the Details tab.

        Verify under External Data Configuration that the table is now using the proper Connection ID.

