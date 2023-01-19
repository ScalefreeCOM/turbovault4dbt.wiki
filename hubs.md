## Hubs *(aka hub_entities)*

This table is all about defining the hub entities within your Data Vault. Here you configure the names of the hubs, which business key they have and where to find them within the source as well as the hashing order.

## Columns

The following columns are required in the table / worksheet called "hub_entities" inside your metadata: 

<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
<th>Hub_Identifier</td>
<th>Target_Hub_Table_Physical_Name</td>
<th>Source_Table_Identifier</td>
<th>Source_Table_Physical_Name</td>
<th>Source_Column_Physical_Name</td>
<th>Business_Key_Physical_Name</td>
<th>Target_Column_Sort_Order</td>
<th>Target_Primary_Key_Physical_Name</td>
</tr>
</table>


## Example

See the following example values for each column. In total, they describe the hub "solution_h" from the source system "Salesforce_Solution".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<th>Column</th>
<th>Example</th>
</tr>
<tr>
<th>Hub_Identifier</td>
<td>H0001</td>
</tr>
<tr>
<th>Target_Hub_Table_Physical_Name</td>
<td>solution_h</td>
</tr>
<tr>
<th>Source_Table_Identifier</td>
<td>SRC001</td>
</tr>
<tr>
<th>Source_Table_Physical_Name</td>
<td>dbt_stage.stage_solution</td>
</tr>
<tr>
<th>Source_Column_Physical_Name</td>
<td>SolutionNumber</td>
</tr>
<tr>
<th>Business_Key_Physical_Name</td>
<td>SolutionNumber</td>
</tr>
<tr>
<th>Target_Column_Sort_Order</td>
<td>1</td>
</tr>
<tr>
<th>Target_Primary_Key_Physical_Name</td>
<td>hk_solution_h</td>
</tr>
</table>
</div>