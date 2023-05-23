### Non-Historized Satellite *(aka non_historized_satellite)*

This table is all about defining the non-historized satellites linked to a parent hub or non-historized link within your Data Vault. Here you configure the names of the non-historized satellites, the names of the columns and where to find them within the source.

## Columns

The following columns are required in the table/worksheet called "non_historized_satellite" inside your metadata: 

<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>NH_Satellite_Identifier</td>
<td>A globally unique identifier of a non-historized satellite.  </td>
</tr>
<tr>
<td>Target_Satellite_Table_Physical_Name</td>
<td>The name of this satellite object. Will be used for naming the generated satellite model. </td>
</tr>
<tr>
<td>Source_Table_Identifier</td>
<td>The global identifier of the source. Used to create a relation between satellite and source. </td>
</tr>
<tr>
<td>Source_Column_Physical_Name</td>
<td>The physical name of the column in the source data. </td>
</tr>
<tr>
<td>Parent_Identifier</td>
<td>The unique identifier of the parent hub or link entity this satellite is attached to. Defined in the metadata </td>
</tr>
<tr>
<td>Parent_Primary_Key_Physical_Name</td>
<td>The physical name of the primary key/hash key from the parent hub or link. </td>
</tr>
<td>Target_Column_Physical_Name</td>
<td>The physical name of the column in the satellite.</td>
</tr>
<tr>
<td>Group_Name(optional)</td>
<td>Defines to which business object group this entry belongs, used for the folder structure of the dbt models as well as the visualization of the entities.</td>
</tr>
</table>


## Example Hub

See the following example values for each column. In total, they describe the non-historized satellite "orders_tpch_n_ns" from the parent hub "orders_h".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>NH_Satellite_Identifier</td>
<td>Target_Satellite_Table_Physical_Name</td>
<td>Source_Table_Identifier</td>
<td>Source_Column_Physical_Name</td>
<td>Parent_Identifier</td>
<td>Parent_Primary_Key_Physical_Name</td>
<td>Target_Column_Physical_Name</td>
<td>Group_Name</td>
</tr>

<tr>
<td>NS0001</td>
<td>orders_tpch_n_ns</td>
<td>SRC0002</td>
<td>O_ORDERSTATUS</td>
<td>H0002</td>
<td>hk_orders_h</td>
<td>O_ORDERSTATUS</td>
<td>Orders</td>
</tr>

<tr>
<td>NS0001</td>
<td>orders_tpch_n_ns</td>
<td>SRC0002</td>
<td>O_TOTALPRICE</td>
<td>H0002</td>
<td>hk_orders_h</td>
<td>O_TOTALPRICE</td>
<td>Orders</td>
</tr>

<tr>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
</tr>

<tr>
<td>NS0001</td>
<td>orders_tpch_n_ns</td>
<td>SRC0002</td>
<td>O_ORDERDATE</td>
<td>H0002</td>
<td>hk_orders_h</td>
<td>O_ORDERDATE</td>
<td>Orders</td>
</tr>
</table>
</div>

## Example Link

See the following example values for each column. In total, they describe the non-historized satellite "orders_tpch_n_ns" from the parent link "orders_part_l".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>NH_Satellite_Identifier</td>
<td>Target_Satellite_Table_Physical_Name</td>
<td>Source_Table_Identifier</td>
<td>Source_Column_Physical_Name</td>
<td>Parent_Identifier</td>
<td>Parent_Primary_Key_Physical_Name</td>
<td>Target_Column_Physical_Name</td>
<td>Group_Name</td>
</tr>

<tr>
<td>NS0002</td>
<td>orders_part_tpch_n_ns</td>
<td>SRC0002</td>
<td>O_ORDERSTATUS</td>
<td>L0001</td>
<td>hk_orders_part_l</td>
<td>O_ORDERSTATUS</td>
<td>Orders</td>
</tr>

<tr>
<td>NS0002</td>
<td>orders_part_tpch_n_ns</td>
<td>SRC0002</td>
<td>O_TOTALPRICE</td>
<td>L0001</td>
<td>hk_orders_part_l</td>
<td>O_TOTALPRICE</td>
<td>Orders</td>
</tr>

<tr>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
</tr>

<tr>
<td>NS0002</td>
<td>orders_part_tpch_n_ns</td>
<td>SRC0002</td>
<td>O_ORDERDATE</td>
<td>L0001</td>
<td>hk_orders_part_l</td>
<td>O_ORDERDATE</td>
<td>Orders</td>
</tr>
</table>
</div>