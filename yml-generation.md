## sources.yml

In addition to generating dbt models for the Raw Vault, TurboVault also supports generating the sources.yml which makes it possible to name and describe the data loaded into your warehouse. 
<br> Further documentation can be found [here](https://docs.getdbt.com/docs/build/sources).

<details>

<summary> Example </summary>

### This example is based on the Snowflake Sample Dataset.


```
version: 2
sources:
  - name: TPCH
    schema: TPC-H_SF1
    tables:
    -  Customer
    -  Orders
    -  Part
    -  Nation
    -  Lineitem
    -  Partsupp
    -  Region
    -  Supplier
```

</details>

## properties.yml

Using TurboVault, it is also possible to generate the properties.yml for each selected source. The properties.yml includes tagging each object with its entity type and implementing standard Data Vault 2.0 tests on the Raw Vault. Included in TurboVault's current version are Unique-, NotNull- and Relationship-Tests.
<br>Check out the [official documentation](https://docs.getdbt.com/docs/build/tests) for further explanation.


<details>

<summary> Example </summary>

### This example is based on the 'Customer' table from the Snowflake Sample Dataset.


```
version: 2
models:
  - name: customer_h
    tags: ['HUB']
    columns:
      - name: hk_customer_h
        tests:
          - unique
          - not_null   
  - name: nation_h
    tags: ['HUB']
    columns:
      - name: hk_nation_h
        tests:
          - unique
          - not_null   
  - name: customer_nation_l
    tags: ['LINK']
    columns:
      - name: hk_customer_nation_l
        tests:
          - unique
          - not_null     
      
      - name: hk_customer_h
        tests:
          - relationships:
              to: ref('customer_h')
              field: hk_customer_h
      - name: hk_nation_h
        tests:
          - relationships:
              to: ref('nation_h')
              field: hk_nation_h
  - name: customer_n_s
    tags: ['SATELLITE']
    tests:
    - dbt_utils.unique_combination_of_columns:
        combination_of_columns: 
          - hk_customer_h
          - ldts    
    columns:
      - name: hk_customer_h
        tests:
          - not_null
          - relationships:
              to: ref('customer_h')
              field: hk_customer_h
  - name: customer_number_tpch_n_ma_s
    tags: ['SATELLITE']
    tests:
    - dbt_utils.unique_combination_of_columns:
        combination_of_columns: 
          - hk_customer_h
          - ldts    
    columns:
      - name: hk_customer_h
        tests:
          - not_null
          - relationships:
              to: ref('customer_h')
              field: hk_customer_h
  - name: customer_p_s
    tags: ['SATELLITE']
    tests:
    - dbt_utils.unique_combination_of_columns:
        combination_of_columns: 
          - hk_customer_h
          - ldts    
    columns:
      - name: hk_customer_h
        tests:
          - not_null
          - relationships:
              to: ref('customer_h')
              field: hk_customer_h
```

</details>