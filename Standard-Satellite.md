### Standard Satellite *(aka standard_satellite)*

This table is all about defining the standard satellites linked to a parent hub or link within your Data Vault. Here you configure the names of the satellites, the names of the columns and where to find them within the source.

## Columns

The following columns are required in the table/worksheet called "standard_satellite" inside your metadata: 

<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>Satellite_Identifier</td>
<td>A globally unique identifier of a satellite.  </td>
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
<td>The unique identifier of the Hub or Link entity defined in the metadata </td>
</tr>
<tr>
<td>Parent_Primary_Key_Physical_Name</td>
<td>The physical name of the primary key/hash key from the parent hub or link. </td>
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


## Example Satellite Hub

See the following example values for each column. In total, they describe the satellite "solution_data_sfdc_lrn_s" from the parent hub "solution_h".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>Satellite_Identifier</td>
<td>Target_Satellite_Table_Physical_Name</td>
<td>Source_Table_Identifier</td>
<td>Source_Column_Physical_Name</td>
<td>Parent_Identifier</td>
<td>Parent_Primary_Key_Physical_Name</td>
<td>Target_Column_Physical_Name</td>
<td>Target_Column_Sort_Order</td>
<td>Group_Name</td>
</tr>

<tr>
<td>S0001</td>
<td>solution_data_sfdc_lrn_s</td>
<td>SRC0001</td>
<td>IsDeleted</td>
<td>H001</td>
<td>hk_solution_h</td>
<td>IsDeleted</td>
<td>1</td>
<td>Solution</td>
</tr>

<tr>
<td>S0001</td>
<td>solution_data_sfdc_lrn_s</td>
<td>SRC0001</td>
<td>SolutionName</td>
<td>H001</td>
<td>hk_solution_h</td>
<td>SolutionName</td>
<td>2</td>
<td>Solution</td>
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
</tr>

<tr>
<td>S0001</td>
<td>solution_data_sfdc_lrn_s</td>
<td>SRC0001</td>
<td>Encryption_Key__c</td>
<td>H001</td>
<td>hk_solution_h</td>
<td>Encryption_Key__c</td>
<td>17</td>
<td>Solution</td>
</tr>
</table>
</div>

## Example Satellite Link

See the following example values for each column. In total, they describe the satellite "solution_data_sfdc_lrn_ls" from the parent link "solution_data_sfdc_lrn_l".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>Satellite_Identifier</td>
<td>Target_Satellite_Table_Physical_Name</td>
<td>Source_Table_Identifier</td>
<td>Source_Column_Physical_Name</td>
<td>Parent_Identifier</td>
<td>Link_Primary_Key_Physical_Name</td>
<td>Target_Column_Physical_Name</td>
<td>Target_Column_Sort_Order</td>
<td>Group_Name</td>
</tr>

<tr>
<td>S0002</td>
<td>solution_data_sfdc_lrn_ls</td>
<td>SRC0001</td>
<td>IsDeleted</td>
<td>L001</td>
<td>hk_solution_data_sfdc_l</td>
<td>IsDeleted</td>
<td>1</td>
<td>Group_Name</td>
</tr>

<tr>
<td>S0002</td>
<td>solution_data_sfdc_lrn_ls</td>
<td>SRC0001</td>
<td>SolutionName</td>
<td>L001</td>
<td>hk_solution_data_sfdc_l</td>
<td>SolutionName</td>
<td>2</td>
<td>Group_Name</td>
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
</tr>

<tr>
<td>S0002</td>
<td>solution_data_sfdc_lrn_ls</td>
<td>SRC0001</td>
<td>Encryption_Key__c</td>
<td>L001</td>
<td>hk_solution_data_sfdc_l</td>
<td>Encryption_Key__c</td>
<td>17</td>
<td>Group_Name</td>
</tr>
</table>
</div>