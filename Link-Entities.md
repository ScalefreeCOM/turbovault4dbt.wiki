 ## Links *(aka link_entities)*

This table is all about defining the link entities within your Data Vault. Here you configure the name of the link and its link hash key, prejoin conditions and the linked hubs.

## Columns

The following columns are required in the table / worksheet called "link_entities" inside your metadata: 

<table border="1" cellpadding = "5">
<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>Link_Identifier</td>
<td>A globally unique identifier of a link object.  </td>
</tr>
<tr>
<td>Target_Link_Table_Physical_Name</td>
<td>The name of this hub object. Will be used for naming the generated link model. </td>
</tr>
<tr>
<td>Source_Table_Identifier</td>
<td>The global identifier of the source. Used to create a relation between link and source. </td>
</tr>
<tr>
<td>Source_Column_Physical_Name</td>
<td>The physical name of the business key column in the source data. </td>
</tr>
<tr>
<tr>
<td>Prejoin_Table_Identifier</td>
<td>The globally unique identifier of the source needed for a prejoin. </td>
</tr>
<tr>
<tr>
<td>Prejoin_Table_Column_Name</td>
<td>The name of the prejoined column.</td>
</tr>
<tr>
<tr>
<td>Prejoin_Extraction_Column_Name</td>
<td>The name of the column that is extracte from the source for the prejoin.</td>
</tr>
<tr>
<tr>
<td>Prejoin_Target_Column_Alias</td>
<td>An optional alias name for the prejoin column.</td>
</tr>
<tr>
<td>Hub_primary_key_physical_name</td>
<td>The physical name of the primary key of the linked hub.</td>
</tr>
<tr>
<tr>
<td>Target_Column_Physical_Name</td>
<td>The physical name of the target column.</td>
</tr>
<tr>
<td>Target_Column_Sort_Order</td>
<td>The position of the business key in the sort order for the hashkey generation. </td>
</tr>
<tr>
<td>Target_Primary_Key_Physical_Name</td>
<td>The physical name of the primary key / hash key for the link object.</td>
</tr>
</table>




## Example

See the following example values for each column. In total, they describe the hub "solution_h" from the source system "Salesforce_Solution".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<th>Link_Identifier</td>
<th>Target_Link_Table_Physical_Name</td>
<th>Source_Table_Identifier</td>
<th>Source_Column_Physical_Name</td>
<th>Prejoin_Table_Identifier</td>
<th>Prejoin_Table_Column_Name</td>
<th>Prejoin_Extraction_Column_Name</td>
<th>Prejoin_Target_Column_Alias</td>
<th>Hub_primary_key_physical_name</td>
<th>Target_Column_Physical_Name</td>
<th>Target_Column_Sort_Order</td>
<th>Target_Primary_Key_Physical_Name</td>
</tr>

<tr>
<td>L0001</td>
<td>solution_contact_sfdc_l</td>
<td>SRC0001</td>
<td>sf4twitter__Contact__c</td>
<td>SRC0002</td>
<td>Id</td>
<td>Contact_Key__c</td>
<td></td>
<td>hk_contact_h</td>
<td>hk_contact_h</td>
<td>2</td>
<td>hk_solution_contact_sfdc_l</td>
</tr>
<tr>
<td>L0001</td>
<td>solution_contact_sfdc_l</td>
<td>SRC0001</td>
<td>SolutionNumber</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>hk_solution_h</td>
<td>hk_solution_h</td>
<td>1</td>
<td>hk_solution_contact_sfdc_l</td>
</tr>
</table>
</div>