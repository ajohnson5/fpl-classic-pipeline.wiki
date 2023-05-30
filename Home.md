## File Structure


```
📦fpl-classic-pipeline
 ┣ 📂.github
 ┃ ┗ 📂workflows
 ┃ ┃ ┣ 📜black.yml
 ┃ ┃ ┣ 📜ruff.yml
 ┃ ┃ ┗ 📜ssh_reploy.yml
 ┣ 📂fpl_classic_pipeline
 ┃ ┣ 📂assets
 ┃ ┃ ┣ 📂queries
 ┃ ┃ ┃ ┣ 📜__init__.py
 ┃ ┃ ┃ ┣ 📜chip_usage.py
 ┃ ┃ ┃ ┣ 📜manager_rank.py
 ┃ ┃ ┃ ┣ 📜points_on_bench.py
 ┃ ┃ ┃ ┣ 📜summary_stats.py
 ┃ ┃ ┃ ┗ 📜transfers.py
 ┃ ┃ ┣ 📜__init__.py
 ┃ ┃ ┣ 📜bq_asset_factory.py
 ┃ ┃ ┣ 📜gameweek_stats.py
 ┃ ┃ ┣ 📜manager_gameweek.py
 ┃ ┃ ┣ 📜manager_gameweek_performance.py
 ┃ ┃ ┣ 📜manager_picks.py
 ┃ ┃ ┣ 📜player_gameweek.py
 ┃ ┃ ┣ 📜players.py
 ┃ ┃ ┗ 📜query_asset_factory.py
 ┃ ┣ 📂partitions
 ┃ ┃ ┣ 📜__init__.py
 ┃ ┃ ┗ 📜partitions.py
 ┃ ┣ 📂resources
 ┃ ┃ ┣ 📜__init__.py
 ┃ ┃ ┣ 📜gcs_parquet_io_manager.py
 ┃ ┃ ┗ 📜google_cloud_config.py
 ┃ ┣ 📂sensors
 ┃ ┃ ┣ 📜__init__.py
 ┃ ┃ ┗ 📜fixture_sensor.py
 ┃ ┣ 📂utils
 ┃ ┃ ┣ 📜__init__.py
 ┃ ┃ ┗ 📜fpl_getter.py
 ┃ ┗ 📜__init__.py
 ┣ 📂terraform
 ┃ ┣ 📂start_up
 ┃ ┃ ┗ 📜start_up_script.sh
 ┃ ┗ 📜main.tf
 ┣ 📜.gitignore
 ┣ 📜.pre-commit-config.yaml
 ┣ 📜Dockerfile_dagster
 ┣ 📜Dockerfile_user
 ┣ 📜README.md
 ┣ 📜dagster.yaml
 ┣ 📜docker-compose.yaml
 ┣ 📜pyproject.toml
 ┣ 📜requirements.txt
 ┗ 📜workspace.yaml
```

## Data Source

The data used for this project is exclusively collected using the Fantasy Premier League API endpoints. There are numerous endpoints depending on the data that you want. A full breakdown can be found [here](https://medium.com/@frenzelts/fantasy-premier-league-api-endpoints-a-detailed-guide-acbd5598eb19).

The main ones I utilised are shown below where {gw} and {manager_id} can be changed accordingly. 

*  https://fantasy.premierleague.com/api/bootstrap-static/ - Main endpoint which contains general information such as teams and player aggregate stats.
*  https://fantasy.premierleague.com/api/event/{gw}/live/ - Player stats for all players in the Premier League for a gameweek = {gw}.
*  https://fantasy.premierleague.com/api/entry/{manager_id}/event/{gw}/picks/ - Manager stats for {manager_id} in gameweek = {gw}.


## Design and Functionality

The aim of this project was to extract manager and player data using the FPL API endpoints for all gameweeks as and when they are completed for a specific Classic League. Once extracted, the data would then need to be come accessible for analysis using SQL and service a Dash web-app. Alternatively a dashboarding tool such as Looker Studio could be substituted for the Dash web-app. The whole pipeline needed to be automated requiring little oversight unless backfills were needed.

The whole pipeline is orchestrated using Dagster. From a high level the pipeline can be split into three sections as seen in the DAG shown below - provided by Dagster's UI, Dagit. As you can see this was taken after gameweek 36.




1. Extract_Transform - These assets, which are partitioned by gameweek, extract data from the endpoints, transform the data and then store it as Parquet files in a GCS bucket.

2. BigQuery - These non-partitioned assets create BigQuery tables by loading all of the required Parquet files in GCS into BigQuery. Since they are not partitioned, the tables are completely reloaded each time the assets are materialized.

3. Analysis - These are optional assets, partitioned by gameweek, which run pre-defined queries on the BigQuery tables which I then store in a GCS bucket and use to service my Dash web-app.


![Dagster Asset DAG](https://user-images.githubusercontent.com/99501368/241185496-b0a862e2-aa58-46a2-a87a-441766d3edb9.PNG)

### Sensor

Initiation of the pipeline is handled using a sensor from Dagster. This sensor checks to see if a new gameweek has been completed every 12 hours, could be configured to every 30 seconds if you want, and if it has then a new partition is added corresponding to the recently completed gameweek. The pipeline is then run for this new partition. Using a sensor along with Dynamic Partitions, detailed below in the partitions section,  eliminates the drawbacks of using a time-based partition or static partition for this particular project.


*   With a time-based partition, you need to define the granularity of time used to partition and run the pipeline, whether it be hourly or weekly. Unfortunately, while games are organised into gameweeks, these gameweeks do not follow a regular weekly schedule. Fixtures are constantly changing due to cup games, international breaks and world cups which in turn alters the gameweek completion time.  Sensors eliminate this headache as it is constantly checking to see if a new gameweek has been finished, and if so adds a partition and kicks off the pipeline.
*   Static partitions, such as [1,2,3,...,38] require manual materialization which sensors once again achieve.



### Partitions/Backfills

As mentioned above most of the assets, apart from the BigQuery assets are partitioned by gameweek. Using these partitions make it very easy to perform backfills for any assets you want via Dagit. To model gameweeks as partitions I utilised Dagster's Dynamic Partitions which will add or remove partitions depending on a trigger of some kind. The trigger for this project was completion of a gameweek - I checked this using the FPL API endpoints.

The BigQuery assets are not partitioned as it was a simpler solution to reload all of the data into the table than try to load in a single file at a time as this would require implementing slowly changing dimensions to keep track of new and old records when performing backfills. Also note the volume of data is relatively minimal for this project and BigQuery does not charge for batch data loading.



### Analysis/Visualisation

I have decided to create a Dash web-app for my visualisations since I wanted greater control over the way I presented the charts. Also a lot of the analysis I wanted to perform was not possible using tools such as Looker Studio or Apache Superset. Regardless I have still included a step in the Getting Started section to connect to the BigQuery Tables in Looker Studio so you can visualise the data right of the bat.

Rather than using the BigQuery tables to service the Dash app I defined some analytical queries which will store their output in a GCS bucket. One of the queries, known as "transfers,"  returns the transfers managers' made for a given gameweek and the number of points the transfers in and out achieved. The results of this query is showcased in the "Transfer Performance" tab.


## To Do List

* Add docstrings to query assets
* Update resource config to utilize Pythonic config
