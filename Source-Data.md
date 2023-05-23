## Source Data *(aka source_data)*

This table is all about defining your source objects of data. Here you configure the names of the sources, where they are located in the database, which metadata they have available, etc.

## Columns

The following columns are required in the table/worksheet called "source_data" inside your metadata: 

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
<td>The name of this object's source system. Will be used for the GUI selection. </td>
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
<tr>
<td>Group_Name(optional)</td>
<td>Defines to which group this entry belongs, for the visualization of the entities</td>
</tr>
</table>


## Example

See the following example values for each column. In total, they describe the object "Solution" from the source system "Salesforce" and the object "Part" from the source system "TPC-H".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<th>Source_Table_Identifier</td>
<th>Source_System</td>
<th>Source_Object</td>
<th>Source_Schema_Physical_Name</td>
<th>Source_Table_Physical_Name</td>
<th>Record_Source_Column</td>
<th>Static_Part_of_Record_Source_Column</td>
<th>Load_Date_Column</td>
<th>Group_Name</td>
</tr>
<tr>
<td>SRC0001</td>
<td>SFDC</td>
<td>Solution </td>
<td>SALESFORCE_STAGE </td>
<td>stage_sfdc_solution </td>
<td>rsrc_file </td>
<td>*/SALESFORCE/06sIPY/Solution/*</td>
<td>edwLoadDate </td>
<td>solution </td>
</tr>
<tr>
<td>SRC0002</td>
<td>TPCH</td>
<td>Part </td>
<td>TPC-H_SF1 </td>
<td>Part </td>
<td>!Part </td>
<td>Part</td>
<td>GETDATE()</td>
<td>Part</td>
</tr>
</table>
</div>