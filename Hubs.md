## Hubs *(aka hub_entities)*

This table is all about defining the hub entities within your Data Vault. Here you configure the names of the hubs, which business key they have and where to find them within the source as well as the hashing order.

## Columns

The following columns are required in the table / worksheet called "hub_entities" inside your metadata: 

<table border="1" cellpadding = "5">
<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>Hub_Identifier</td>
<td>A globally unique identifier of this one hub object.  </td>
</tr>
<tr>
<td>Target_Hub_Table_Physical_Name</td>
<td>The name of this hub object. Will be used for naming the generated hub model. </td>
</tr>
<tr>
<td>Source_Table_Identifier</td>
<td>The global identifier of the source. Used to create a relation between hub and source. </td>
</tr>
<tr>
<td>Source_Table_Physical_Name</td>
<td>The physical name of the table that holds the data of this source object. </td>
</tr>
<tr>
<td>Source_Column_Physical_Name</td>
<td>The physical name of the business key column in the source data. </td>
</tr>
<tr>
<td>Business_Key_Physical_Name</td>
<td>The physical name of the business key column in the hub.</td>
</tr>
<tr>
<td>Target_Column_Sort_Order</td>
<td>The position of the business key in the sort order for the hashkey generation. Influences the order of composite business keys.</td>
</tr>
<tr>
<td>Target_Primary_Key_Physical_Name</td>
<td>The physical name of the primary key / hash key for the hub object.</td>
</tr>
<tr>
<td>Record_Tracking_Satellite</td>
<td>A flag that indicates if a record tracking satellite should be generated. Inputs are 1 and 0 or empty. 1 if you want to create a record trecking satellite, 0 or empty if not.</td>
</tr>
</table>




## Example

See the following example values for each column. In total, they describe the hub "solution_h" from the source system "Salesforce_Solution".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<th>Hub_Identifier</td>
<th>Target_Hub_Table_Physical_Name</td>
<th>Source_Table_Identifier</td>
<th>Source_Table_Physical_Name</td>
<th>Source_Column_Physical_Name</td>
<th>Business_Key_Physical_Name</td>
<th>Target_Column_Sort_Order</td>
<th>Target_Primary_Key_Physical_Name</td>
<th>Record_Tracking_Satellite</td>
</tr>
<tr>
<td>H0001</td>
<td>solution_h</td>
<td>SRC001</td>
<td>dbt_stage.stage_solution</td>
<td>SolutionNumber</td>
<td>SolutionNumber</td>
<td>1</td>
<td>hk_solution_h</td>
<td>1</td>
</tr>
<tr>
<td>H0001</td>
<td>solution_h</td>
<td>SRC001</td>
<td>dbt_stage.stage_solution</td>
<td>TestNumber</td>
<td>TestNumber</td>
<td>2</td>
<td>hk_solution_h</td>
<td>1</td>
</tr>
</table>
</div>