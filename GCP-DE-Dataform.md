# Create and execute a SQL workflow in Dataform

* Task 1. Create a Dataform repository
* Task 2. Create and initialize a Dataform development workspace
* Task 3. Create a SQLX file for defining a view
* Task 4. Create a SQLX file for table definition
* Task 5. Grant Dataform access to BigQuery
* Task 6. Execute the workflow


Task 1. Create a Dataform repository
    In the Console, expand the Navigation menu, then select BigQuery > Dataform.

    Click CREATE REPOSITORY.

    On the Create repository page, do the following:

    In the Repository ID field, enter quickstart-repository.

    In the Region list, select us-east1.

    Click CREATE.

    Once the repository is created, you will see the Dataform service account. Please copy this down, so you can use it later to assign necessary permissions.

    Click Go to Repositories.

        service-459973300735@gcp-sa-dataform.iam.gserviceaccount.com:

        roles/bigquery.jobUser on qwiklabs-gcp-03-c5499b7bc080


Task 2. Create and initialize a Dataform development workspace

    On the Dataform page, click on the quickstart-repository repository you just created.

    Click CREATE DEVELOPMENT WORKSPACE.

    In the Create development workspace window, do the following:

    In the Workspace ID field, enter quickstart-workspace.

    Click CREATE.

    Once created, click on the quickstart-workspace development workspace.

    Click INITIALIZE WORKSPACE.

Task 3. Create a SQLX file for defining a view
    In this section, you define a view that you will later use as a data source for a table.

    In the Files pane, next to definitions, click the More menu.

    Click Create file.

    In the Create new file pane, do the following:

    In the Add a file path field, enter definitions/quickstart-source.sqlx.

    Click CREATE FILE.

    Define a view
    In the Files pane, expand the definitions folder.

    Click quickstart-source.sqlx.

    In the file, enter the following code snippet:

        config {
        type: "view"
        }

        SELECT
        "apples" AS fruit,
        2 AS count
        UNION ALL
        SELECT
        "oranges" AS fruit,
        5 AS count
        UNION ALL
        SELECT
        "pears" AS fruit,
        1 AS count
        UNION ALL
        SELECT
        "bananas" AS fruit,
        0 AS count
        
Task 4. Create a SQLX file for table definition
    In the following sections, you define the table type in a SQLX file, and then write a SELECT statement to define the table structure within the same file.

    In the Files pane, next to definitions, click the More menu, and then select Create file.

    In the Add a file path field, enter definitions/quickstart-table.sqlx.

    Click CREATE FILE.

    Define the table type, structure and dependencies
    In the Files pane, expand the definitions directory.

    Select quickstart-table.sqlx, and then enter the following table type and SELECT statement:

    config {
    type: "table"
    }

    SELECT
    fruit,
    SUM(count) as count
    FROM ${ref("quickstart-source")}
    GROUP BY 1

Task 5. Grant Dataform access to BigQuery
    In the Google Cloud console, on the Navigation menu (Navigation menu icon), select IAM & Admin > IAM.

    Click VIEW BY PRINCIPALS. Next, click GRANT ACCESS

    In the New principals field, enter your Dataform service account ID.

    In the Select a role drop-down list, select the BigQuery Job User role.

    Click Add another role, and then in the Select a role drop-down list, select the BigQuery Data Editor role.

    Click Add another role, and then in the Select a role drop-down list, select the BigQuery Data Viewer role.

    Click Save.


Task 6. Execute the workflow
    In the Console, go to Navigation Menu > BigQuery > Dataform.

    Click on quickstart-repository to open the repository.

    Click on quickstart-workspace to open the development workspace.

    On the quickstart-workspace page, click START EXECUTION.

    Click Execute actions.

    Click All actions tab.

    In the Execute pane, click START EXECUTION.

    Dataform uses the default repository settings to create the contents of your workflow in a BigQuery dataset called dataform.

******

##first_view.sqlx
-- This is an example SQLX file to help you learn the basics of Dataform.
-- Visit https://cloud.google.com/dataform/docs/sql-workflows for more information on how to configure your SQL workflow.

-- You can delete this file, then commit and push your changes to your repository when you are ready.

-- Config blocks allow you to configure, document, and test your data assets.
config {
  type: "view", // Creates a view in BigQuery. Try changing to "table" instead.
  columns: {
    test: "A description for the test column", // Column descriptions are pushed to BigQuery.
  }
}

-- The rest of a SQLX file contains your SELECT statement used to create the table.

SELECT 1 as test



##quickstart-source.sqlx
config {
  type: "view"
}

SELECT
  "apples" AS fruit,
  2 AS count
UNION ALL
SELECT
  "oranges" AS fruit,
  5 AS count
UNION ALL
SELECT
  "pears" AS fruit,
  1 AS count
UNION ALL
SELECT
  "bananas" AS fruit,
  0 AS count


##qucikstart-table.sqlx
config {
  type: "table"
}

SELECT
  fruit,
  SUM(count) as count
FROM ${ref("quickstart-source")}
GROUP BY 1


##second_view.sqlx
config { type: "view" }

-- Use the ref() function to manage dependencies.
-- Learn more about ref() and other built in functions here: https://cloud.google.com/dataform/docs/dataform-core

SELECT test from ${ref("first_view")}

