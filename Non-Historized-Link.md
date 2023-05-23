## Non-Historized Link *(aka non_historized_link)*

This table is all about defining the non-historized link entities within your Data Vault. Here you configure the names of the links, foreign keys (e.g. Hub Hashkeys) and detailed information about possible prejoins.

## Columns

The following columns are required in the table/worksheet called "non_historized_link" inside your metadata: 

<table border="1" cellpadding = "5">
<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>NH_Link_Identifier</td>
<td>A globally unique identifier of this one link object.  </td>
</tr>
<tr>
<td>Target_Link_Table_Physical_Name</td>
<td>The name of this link object. Will be used for naming the generated link model. </td>
</tr>
<tr>
<td>Source_Table_Identifier</td>
<td>The global identifier of the source. Used to create a relation between link and source. </td>
</tr>
<tr>
<td>Source_column_physical_name</td>
<td>The physical name of the column that holds the business key of the source. </td>
</tr>
<tr>
<td>Prejoin_Table_Identifier(optional)</td>
<td>The globally unique identifier of the source that is needed for the prejoin. </td>
</tr>
<tr>
<td>Prejoin_Table_Column_Name(optional)</td>
<td>The physical name of the business key inside the original source table, that refers to the source data. </td>
</tr>
<tr>
<td>Prejoin_Extraction_Column_Name(optional)</td>
<td>The physical name of the business key inside the prejoined table. </td>
</tr>
<tr>
<td>Prejoin_Target_Column_Alias(optional)</td>
<td>An optional column to give the prejoined business key an alias. </td>
</tr>
<tr>
<td>Hub_Identifier(optional)</td>
<td>The unique identifier of the parent hub entity this link is attached to.  Defined in the metadata</td>
</tr>
<tr>
<td>Hub_primary_key_physical_name(optional)</td>
<td>The physical name of the primary key/hash key column of a referenced hub.</td>
</tr>
<tr>
<td>Target_column_physical_name</td>
<td>The physical name of the column in the target link table.</td>
</tr>
<tr>
<td>Target_Column_Sort_Order</td>
<td>The position of the business key in the sort order for the hashkey generation. </td>
</tr>
<tr>
<td>Target_Primary_Key_Physical_Name</td>
<td>The physical name of the primary key/hash key for the link object.</td>
</tr>
<tr>
<td>Record_Tracking_Satellite(optional)</td>
<td>A flag that indicates if a record tracking satellite should be generated. Inputs are 1 and 0 or empty. 1 if you want to create a record tracking satellite, 0 or empty if not.</td>
</tr>
<tr>
<td>Group_Name(optional)</td>
<td>Defines to which business object group this entry belongs, used for the folder structure of the dbt models as well as the visualization of the entities.</td>
</tr>
</table>

## Example

See the following example values for each column. In total, they describe the non-historized link "creditcard_transactions_nl" between the hubs "accounts_pleo_h" and "employees_pleo_h" from the source system "Pleo".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<th>NH_Link_Identifier</td>
<th>Target_link_table_physical_name</td>
<th>Source_Table_Identifier</td>
<th>Source_column_physical_name</td>
<th>Prejoin_Table_Identifier</td>
<th>Prejoin_Table_Column_Name</td>
<th>Prejoin_Extraction_Column_Name</td>
<th>Prejoin_Target_Column_Alias</td>
<th>Hub_Identifier</td>
<th>Hub_primary_key_physical_name</td>
<th>Target_column_physical_name</td>
<th>Target_Column_Sort_Order</td>
<th>Target_Primary_Key_Physical_Name</td>
<th>Record_Tracking_Satellite</td>
<td>Group_Name</td>
</tr>
<tr>
<td>NL0004</td>
<td>creditcard_transactions_nl</td>
<td>SRC0010</td>
<td>acc_id</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>H0007</td>
<td>hk_accounts_pleo_h</td>
<td>hk_accounts_pleo_h</td>
<td>1</td>
<td>hk_creditcard_transactions_nl</td>
<td>0</td>
<td>expenses</td>
</tr>
<tr>
<td>NL0004</td>
<td>creditcard_transactions_nl</td>
<td>SRC0010</td>
<td>emp_id</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>H0008</td>
<td>hk_employees_pleo_h</td>
<td>hk_employees_pleo_h</td>
<td>2</td>
<td>hk_creditcard_transactions_nl</td>
<td>0</td>
<td>expenses</td>
</tr>
<tr>
<td>NL0004</td>
<td>creditcard_transactions_nl</td>
<td>SRC0010</td>
<td>timestamp</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>timestamp</td>
<td>3</td>
<td>hk_creditcard_transactions_nl</td>
<td>0</td>
<td>expenses</td>
</tr>
<tr>
<td>NL0004</td>
<td>creditcard_transactions_nl</td>
<td>SRC0010</td>
<td>receipt_id</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>receipt_id</td>
<td></td>
<td></td>
<td>0</td>
<td>expenses</td>
</tr>
</table>
</div>