## Entity-Relationship-Diagram Visualization


TurboVault4dbt allows users to visualize their Data Vault Model using DBDocs. Based on Your metadata, TurboVault4dbt is able to generate a .dbml file which is parsed to DBDocs to create an Entity-Relationship-Diagram of Your Data Vault model.
The diagram includes highlighting primary keys and references between entities as well as clustering the entities based on their group allocation.

This screenshot is an example of an Entity-Relationship-Diagram based on the Snowflake Sample Dataset. It is also publicly available on [ DBDocs Documentation](https://dbdocs.io/hle/TPCH_Data?view=relationships).
![ER_diagram](https://user-images.githubusercontent.com/78927659/236477590-5b78dcfc-dcdb-4f0e-afb1-b565a770e430.png)



To use this feature, DBDocs needs to be installed and the user needs to be logged in. Please follow these instruction to [install DBDocs](https://dbdocs.io/docs).