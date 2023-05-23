### Multiactive Satellite *(aka multiactive_satellite)*

This table is all about defining the multi-active satellites linked to a parent hub or link within your Data Vault. Here you configure the names of the multi-active satellites, the names of the columns and where to find them within the source.

## Columns

The following columns are required in the table/worksheet called "multiactive_satellite" inside your metadata: 

<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>MA_Satellite_Identifier</td>
<td>A globally unique identifier of a multi-active satellite.  </td>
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
<tr>
<td>Multi_Active_Attributes</td>
<td>The multi-active attribute or attributes of the satellite separated by a ; </td>
</tr>
<tr>
<td>Target_Column_Physical_Name</td>
<td>The physical name of the column in the satellite.</td>
</tr>
<tr>
<td>Target_Column_Sort_Order</td>
<td>The position of the column in the sort order for hashdiff generation. </td>
</tr>
<tr>
<td>Group_Name(optional)</td>
<td>Defines to which business object group this entry belongs, used for the folder structure of the dbt models as well as the visualization of the entities.</td>
</tr>
</table>


## Example

See the following example values for each column. In total, they describe the multi-active satellite "customer_number_tpch_n_ma_s" from the parent hub "customer_h".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>MA_Satellite_Identifier</td>
<td>Target_Satellite_Table_Physical_Name</td>
<td>Source_Table_Identifier</td>
<td>Source_Column_Physical_Name</td>
<td>Parent_Identifier</td>
<td>Parent_Primary_Key_Physical_Name</td>
<td>Multi_Active_Attributes</td>
<td>Target_Column_Physical_Name</td>
<td>Target_Column_Sort_Order</td>
<td>Group_Name</td>
</tr>

<tr>
<td>MAS0001</td>
<td>customer_number_tpch_n_ma_s</td>
<td>SRC0001</td>
<td>C_ACCTBAL</td>
<td>H001</td>
<td>hk_customer_h</td>
<td>C_NUMBER;C_FAX</td>
<td>C_ACCTBAL</td>
<td>1</td>
<td>Customer</td>
</tr>

<tr>
<td>MAS0001</td>
<td>customer_number_tpch_n_ma_s</td>
<td>SRC0001</td>
<td>C_COMMENT</td>
<td>H001</td>
<td>hk_customer_h</td>
<td>C_NUMBER;C_FAX</td>
<td>C_COMMENT</td>
<td>2</td>
<td>Customer</td>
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
<td>...</td>
<td>...</td>
</tr>

<tr>
<td>MAS0001</td>
<td>customer_number_tpch_n_ma_s</td>
<td>SRC0001</td>
<td>C_MKTSEGMENT</td>
<td>H001</td>
<td>hk_customer_h</td>
<td>C_NUMBER;C_FAX</td>
<td>C_MKTSEGMENT</td>
<td>17</td>
<td>Customer</td>
</tr>
</table>
</div>