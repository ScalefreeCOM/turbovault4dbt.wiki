## Source Data *(aka source_data)*

This table is all about defining your source objects of data. Here you configure the names of the sources, where they are located in the database, which metadata they have available, etc.

## Columns

The following columns are required in the table / worksheet called "source_data" inside your metadata: 

<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>Source_Table_Identifier</td>
<td>A globally unique identifier of this one source object.  </td>
</tr>
<tr>
<td>Source_System</td>
<td>The name of this objects source system. Will be used for the GUI selection. </td>
</tr>
<tr>
<td>Source_Object</td>
<td>The name of this object inside the source system. Will be used for the GUI selection. </td>
</tr>
<tr>
<td>Source_Schema_Physical_Name</td>
<td>The physical name of the schema within the database, where this object is located. </td>
</tr>
<tr>
<td>Source_Table_Physical_Name</td>
<td>The physical name of the table that holds the data of this source object. </td>
</tr>
<tr>
<td>Record_Source_Column</td>
<td>The name of the column, that holds info about the record source of each entry. Could also be a technical metadata column, like "_FILE_NAME" in BigQuery. </td>
</tr>
<tr>
<td>Static_Part_of_Record_Source_Column</td>
<td>

The static part inside the record source column. Check [here](https://github.com/ScalefreeCOM/datavault4dbt/wiki/rsrc_static-Attribute) for more information. </td>
</tr>
<tr>
<td>Load_Date_Column</td>
<td>The name of the column that holds info about the load date of the data. </td>
</tr>
</table>


## Example

See the following example values for each column. In total, they describe the object "Solution" from the source system "Salesforce".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<th>Column</th>
<th>Example</th>
</tr>
<tr>
<td>Source_Table_Identifier</td>
<td>SRC0001</td>
</tr>
<tr>
<td>Source_System</td>
<td>SFDC</td>
</tr>
<tr>
<td>Source_Object</td>
<td>Solution </td>
</tr>
<tr>
<td>Source_Schema_Physical_Name</td>
<td>SALESFORCE_STAGE </td>
</tr>
<tr>
<td>Source_Table_Physical_Name</td>
<td>stage_sfdc_solution </td>
</tr>
<tr>
<td>Record_Source_Column</td>
<td>rsrc_file </td>
</tr>
<tr>
<td>Static_Part_of_Record_Source_Column</td>
<td>*/SALESFORCE/06sIPY/Solution/*</td>
</tr>
<tr>
<td>Load_Date_Column</td>
<td>edwLoadDate </td>
</tr>
</table>
</div>