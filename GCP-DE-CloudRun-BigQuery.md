# Use Cloud Run Functions to Load BigQuery

Overview:

A Cloud Run function is a piece of code that runs in response to an event, such as an HTTP request, a message from a messaging service, or a file upload. Cloud events are things that happen in your cloud environment. These might be things like changes to data in a database, files added to a storage system, or a new virtual machine instance being created.

Since Cloud Run functions are event-driven, they only run when something happens. This makes them a good choice for tasks that need to be done quickly or that don't need to be running all the time.

This hands-on lab shows you how to create, deploy, and test a Cloud Run function which will load a BigQuery table using the Google Cloud SDK.

Objective:
* Create a Cloud Run function
* Deploy and test the Cloud Run function
* View data in BigQuery and Cloud Run function logs


Task 1. Enable APIs

    * set your Project ID variable:
    export PROJECT_ID=$(gcloud config get-value project)

    * set the Region variable
    export REGION=europe-west1
    gcloud config set compute/region $REGION

    * set the configuration variables:
    gcloud config set run/region $REGION
    gcloud config set run/platform managed
    gcloud config set eventarc/location $REGION

    * enable all necessary services:
    gcloud services enable \
    artifactregistry.googleapis.com \
    cloudfunctions.googleapis.com \
    cloudbuild.googleapis.com \
    eventarc.googleapis.com \
    run.googleapis.com \
    logging.googleapis.com \
    pubsub.googleapis.com

Task 2. Set required permissions

    * set the PROJECT_NUMBER variable:
    export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')

    * grant the default Compute Engine service account within your project the necessary permissions to receive events from Eventarc:
    gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:$PROJECT_NUMBER-compute@developer.gserviceaccount.com" \
    --role="roles/eventarc.eventReceiver"

    * retrieve the Cloud Storage service agent for your project, and grant it the permission to publish messages to Pub/Sub topics:
    SERVICE_ACCOUNT="$(gcloud storage service-agent --project=$PROJECT_ID)"

    gcloud projects add-iam-policy-binding $PROJECT_ID \
        --member="serviceAccount:${SERVICE_ACCOUNT}" \
        --role='roles/pubsub.publisher'
    

Task 3. Create the function
    *create and open a file named index.js
    vi index.js
    /**
* index.js Cloud Function - Avro on GCS to BQ
*/
const {Storage} = require('@google-cloud/storage');
const {BigQuery} = require('@google-cloud/bigquery');

const storage = new Storage();
const bigquery = new BigQuery();

exports.loadBigQueryFromAvro = async (event, context) => {
    try {
        // Check for valid event data and extract bucket name
        if (!event || !event.bucket) {
            throw new Error('Invalid event data. Missing bucket information.');
        }

        const bucketName = event.bucket;
        const fileName = event.name;

        // BigQuery configuration
        const datasetId = 'loadavro';
        const tableId = fileName.replace('.avro', ''); 

        const options = {
            sourceFormat: 'AVRO',
            autodetect: true, 
            createDisposition: 'CREATE_IF_NEEDED',
            writeDisposition: 'WRITE_TRUNCATE',     
        };

        // Load job configuration
        const loadJob = bigquery
            .dataset(datasetId)
            .table(tableId)
            .load(storage.bucket(bucketName).file(fileName), options);

        await loadJob;
        console.log(`Job ${loadJob.id} completed. Created table ${tableId}.`);

    } catch (error) {
        console.error('Error loading data into BigQuery:', error);
        throw error; 
    }
};


Task 4. Create a Cloud Storage bucket and BigQuery dataset

    * create a new Cloud Storage bucket as a staging location:
    gcloud storage buckets create gs://$PROJECT_ID --location=$REGION

    * create a BQ dataset to store the data:
    bq mk -d  loadavro


Task 5. Deploy your function

    * install the two javascript libraries to read from Cloud Storage and store the output in BigQuery:
    npm install @google-cloud/storage @google-cloud/bigquery

    * deploy the function:
    gcloud functions deploy loadBigQueryFromAvro \
    --gen2 \
    --runtime nodejs20 \
    --source . \
    --region $REGION \
    --trigger-resource gs://$PROJECT_ID \
    --trigger-event google.storage.object.finalize \
    --memory=512Mi \
    --timeout=540s \
    --service-account=$PROJECT_NUMBER-compute@developer.gserviceaccount.com 

    * confirm that the trigger was successfully created. The output will be similar to the following: --retry deploy incase earlier deploy was not successful
    
    gcloud eventarc triggers list --location=$REGION


    * download the Avro file that will be processed by the Cloud Run function for storage in BigQuery:
    wget https://storage.googleapis.com/cloud-training/dataengineering/lab_assets/idegc/campaigns.avro

    * move the Avro file to the staging Cloud Storage bucket you created earlier. This action will trigger the Cloud Run function
    gcloud storage cp campaigns.avro gs://qwiklabs-gcp-04-5e338cf0c458


Task 6. Confirm that the data was loaded into BigQuery
    check to confirm that the data processed by the Cloud Run function has been successfully loaded into BigQuery by querying the loadavro.campaigns table using the bq command

    * command to view the data in the new table in BigQuery, using the bq command:
    bq query \
 --use_legacy_sql=false \
 'SELECT * FROM `loadavro.campaigns`;'


 Task 7. View logs

    *command to examine the logs for your Cloud Run function:
        gcloud logging read "resource.labels.service_name=loadBigQueryFromAvro"

        