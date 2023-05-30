If you want to join in on the fun and inspect the performance of your own league then there are three entry points.

*  Complete deployment with Terraform - branch = main
*  Docker-Compose only deployment - branch = main
*  Local deployment - branch = local

If you just want to get the pipeline up and running then I would suggest using the local deployment as this requires the least configuration and preparation. With all of the deployments I assume you have a GCP account and have your service-account credentials stored on your machine. The environment variable 
`GOOGLE_APPLICATION_CREDENTIALS` must point to the location of your credentials json file. More information can be found here: [Credentials](https://cloud.google.com/iam/docs/keys-create-delete#iam-service-account-keys-create-console). There is an additional section at the bottom of this page for visualising your data using Looker Studio.



### Local Deployment

1. Clone the fpl-classic-league repository to your local machine and navigate into it in the CLI tool of your choice.
2. Switch to the "local" branch - `git switch local`
3. Set up and active a Python virtual environment. Linux commands are shown below.
    1. `python3 -m venv venv`
    2. `source venv/bin/activate`
4. Run `pip install -r requirements.txt`
5. Create a .env file with the following variables and fill out the contents. This is where you specify the League ID you want to use for the project.
```shell
PROJECT_ID=<GCP PROJECT ID>
PROJECT_DATASET=<BigQuery Dataset Name>
PROJECT_BUCKET=<GCS Bucket Name>
LEAGUE_ID=<FPL League ID>
POSTGRES_USERNAME=admin
POSTGRES_PASSWORD=<password of choice>
POSTGRES_DB=fpl_db
```
6. If the GCP project, dataset and bucket do not already exist, create then before proceeding.
7. Run `dagster dev`.
8. Optional - If you wish to use Dagit, Dagster's UI, visit http://localhost:3000/ in your web browser. 


### Docker-Compose Deployment
This guide assumes you already have docker-compose installed but if not there are many guides out there for you depending on your OS.
1. Clone the fpl-classic-league repository to your local machine and navigate into it in the CLI tool of your choice.
2. Switch to the "main" branch - `git switch main`
3. Follow step 5 and 6 from the Local deployment above.
4. Run `docker-compose build` and then `docker-compose up`.
5. Optional - If you wish to use Dagit, Dagster's UI, visit http://localhost:3000/ in your web browser.



### Terraform Deployment
This guide assumes you already have Terraform installed but once again there are many guides out there for you depending on your OS.
1. Clone the fpl-classic-league repository to your local machine and navigate into it in the CLI tool of your choice.
2. Switch to the "main" branch - `git switch main`
3. Follow steps 5 from the Local deployment above. Check the GCP project also exists already.
4. Navigate into the terraform folder within the repository.
5. Run the following commands:
    1. `terraform init`
    2. `terraform validate`
    3. `terraform plan`
    4. `terraform apply` - If asked for confirmation type yes.
6. Optional - If you wish to use Dagit, Dagster's UI, you first need to port forward port 3000. Then you can visit http://localhost:3000/ in your web browser.


### Looker Studio

1.  Navigate to https://lookerstudio.google.com/datasources/create/
2.  Search for "BigQuery" and select the BigQuery connector.
3.  Select the project and dataset you specified in the .env file earlier. Choose which of the three tables you want to visualise.
4.  Click "CONNECT" in the top right hand corner.
5.  Once this is completed you can create a report by clicking the "CREATE REPORT" button once again in the top right corner.
6.  Drag and drop as you wish. A basic example can be seen here: [Looker Studio Dashboard](https://lookerstudio.google.com/s/lki_J_LTn8M).

### FAQ

1. Only the first gameweek of data is added when I start the pipeline?

    * This is because the pipeline is initiated by a sensor which checks if a gameweek is completed and increments after each successful run. This sensor runs every 12 hours but can easily be changed to say 30 seconds in the `fixture_sensor.py` file. Once changed the pipeline will run the pipeline every 30 seconds for a gameweek until no more completed gameweeks are left. Alternatively you can add the gameweek partitions you desire in Dagit and then materialize the assets you want for the partitions you want.

2. I have run the pipeline for the gameweeks I want, but what do I do now that I have the data?
    *  You can run SQL queries on the BigQuery tables depending on your interests. Some examples can be seen in the asset group "Analytics" such as transfers a manager made. 
    *  Additionally you can connect to a reporting tool to create dashboards and visualisations. Since we are working with GCP it is easy to connect your BigQuery tables to Looker Studio. 

3. Data is not being collected for all of the managers in my league?
    *  The pipeline will only collect data from the first 50 managers in the league so I would recommend only selecting a small league. Using a larger league will increase both the run times for the pipeline but also the costs for the GCP services.

4. I am using the "docker-compose" deployment and have tried to run `docker-compose up` after previously stopping the containers and there is now an error appearing.
    * I am using the `DockerRunLauncher` in Dagster which creates a docker container and actually executes the code when a run is initiated. Once the code has finished executing the newly created container is exited. These containers are created using the same image as the user_code container which seems to cause an issue when you want to redeploy the docker containers. To rectify this issue we can remove these "extra" containers once they have exited using the command `docker rm $(docker ps -a -f status=exited -q)`.

5. How much does it cost to run this pipeline?
    * If you are running either the local or docker-compose deployment then the costs of the pipeline will be very minimal as you will most likely stay within the GCP free tier. However for the terraform deployment the cost can quickly add up to the virtual machine. 

6. Where is the code for the Dash web app?

    * The code is not in this GitHub repository since I wanted to keep this project self-contained and focus on the data engineering aspect.

