Welcome to the turbovault4dbt wiki!

## What is TurboVault4dbt?
TurboVault4dbt is an open source tool that automatically generates dbt models according to our datavault4dbt-templates. It uses a metadata input of Your Data Vault 2.0 from one of the supported databases and creates ready-to-process dbt-models.

## What are the prerequisites to use TurboVault4dbt?
TurboVault4dbt requires a metadata analysis done by hand and stored in a supported metadata storage. Furthermore, Python must be installed as TurboVault4dbt is a software written in Python.

## How does my metadata needs to look like?
Your metadata needs to be stored in the following five tables/worksheets: source_data, hub_entities, link_entities, hub_satellites, link_satellites. You can find a detailed description of each table on sidebar on the right side.

## Where can I store my metadata?
Currently, TurboVault4dbt supports metadata input from Snowflake, BigQuery, GoogleSheets and Excel. Our developers are constantly working on adding new connectors for more databases.

## How do I install TurboVault4dbt?
To install Turbovault4dbt follow the instructions on [this page](https://github.com/ScalefreeCOM/turbovault4dbt/wiki/installation).
## How do I connect TurboVault4dbt with my metadata?
You can configure the connection to Your metadata storage in the config.ini. Further explanation for the configuration input can be found here (link to config-explanation).

## How do I execute TurboVault4dbt?
To execute TurboVault4dbt, You need Python installed. Execute the script according to Your database, where Your metadata is stored e.g. Snowflake --> turbovault_snowflake.py, BigQuery --> turbovault_bigquery.py, and so on.