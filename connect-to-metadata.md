# How to connect to your metadata

Turbovault4dbt supports various platforms for your metadata storage. Learn how to properly connect it to turbovault4dbt here!

## Snowflake

### Prerequisites

For using Turbovault4dbt you have to ensure the following prerequisites: 
- Having all five metadata tables within the same schema
- Having a role that can access the database and the schema where the metadata is located in
- Having the credentials to a user that can access the above

### Parameters

To connect Turbovault4dbt with your Snowflake Account, you have to add the following 5 parameters to your config.ini: 

    [Snowflake]
    account_identifier = <your_snowflake_account>
    database = <your_database>
    warehouse = <your_warehouse>
    role = <your_role>
    meta_schema = <schema_of_metadata>
    credential_path = <absolute_path_of_credential_file>

- **account_identifier**: Specify your account identifier. Follow [these notes](https://docs.snowflake.com/en/user-guide/python-connector-api.html#label-account-format-info) for help.
- **database**: Name of the default database to use.
- **warehouse**: Name of the default warehouse to use.
- **role**: Name of the default role to use.
- **meta_schema**: Name of the schema inside the database that holds the five [metadata](metadata.md) tables. 
- **credential_path**: Absolute path to an .ini file that needs to look like this:

### 


    [main]
    SNOWFLAKE_USER_NAME = <your_user_name>
    SNOWFLAKE_PASSWORD = <your_password>


## BigQuery

### Prerequisites

- Enable the [Google BigQuery API](https://cloud.google.com/bigquery) for your BigQuery project
- 


To connect Turbovault4dbt with your Google BigQuery database, you have to add the following 2 parameters to your config.ini:

    [BigQuery]
    metadata_dataset = <your_dataset>
    credential_path = <absolute_path_of_credential_file>

- **metadata_dataset**: Name of the dataset (aka schema) within the database that your credentials have access to.
- **credential_path**: 