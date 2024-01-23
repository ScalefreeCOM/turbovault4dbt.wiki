<h2> Reference Data </h2>
The 'classic' way to model reference table would typicall only include one reference table, that holds both the reference keys and the descriptive data. It was optional to split attributes into separate reference satellites. 

But after years of seeing reference data in action, we would now always recommend to directly split all descriptive reference data into separate satellites. The main advantage is to directly be ahead of future changing requirements regarding historization, privacy regulations or additional source systems.

- **reference Hub**: An entity that holds the reference key(s) for a reference object.
- **reference Satellites**: Satellites attached to a reference Hub that store the descriptive data and keep track of changes over time. Similar to regular Satellites, multiple satellites can be attached to one reference Hub.
- **reference Tables**: A presentation layer that re-unites a reference Hub with all its reference Satellites. Typically this would be done only virtually, but in some cases this object might be materialised as a table. Datavault4dbt allows users to historize these objects in three different ways; store only the latest descriptive data, capture all deltas, or apply a snapshot-based pattern.

## Columns

You will need to configure three tables/worksheets in Your metadata:

<h3> ref_hub </h3>
<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>Reference_Hub_Identifier</td>
<td>A globally unique identifier of a reference hub.  </td>
</tr>
<tr>
<td>Target_Reference_table_physical_name</td>
<td>The name of this reference hub object. </td>
</tr>
<tr>
<td>Source_Table_Identifier</td>
<td>The global identifier of the source. Used to create a relation between reference hub and source. </td>
</tr>
<tr>
<td>Source_Column_Physical_Name</td>
<td>The physical name of the column in the source data. </td>
</tr>
<tr>
<td>Target_Column_Sort_Order</td>
<td>The position of the business key in the sort order for the hashkey generation. Influences the order of composite business keys. </td>
</table>

<h3> ref_sat </h3>
<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>Reference_Satellite_Identifier</td>
<td>A globally unique identifier of a reference satellite.  </td>
</tr>
<tr>
<td>Target_Reference_table_physical_name</td>
<td>The name of this reference satellite object. </td>
</tr>
<tr>
<td>Source_Table_Identifier</td>
<td>The global identifier of the source. Used to create a relation between reference satellite and source. </td>
</tr>
<tr>
<td>Parent_Table_Identifier</td>
<td>The unique identifier of the Parent Hub or Link entity defined in the metadata </td>
<tr>
<td>Source_Column_Physical_Name</td>
<td>The physical name of the column in the source data. </td>
</tr>
<tr>
<td>Target_Column_Sort_Order</td>
<td>The position of the business key in the sort order for the hashkey generation. Influences the order of composite business keys. </td>
</table>

<h3> ref_table </h3>
<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>Reference_Table_Identifier</td>
<td>A globally unique identifier of a reference table.  </td>
</tr>
<tr>
<td>Target_Reference_table_physical_name</td>
<td>The name of this reference table object. </td>
</tr>
<tr>
<td>Referenced_Hub</td>
<td>The global identifier of the underlying reference hub. </td>
</tr>
<tr>
<td>Referenced_Satellite</td>
<td>The global identifier of the underlying reference satellites. </td>
</tr>
<tr>
<td>Included_Columns</td>
<td>When defining columns to include only the specified columns will be selected from that satellite. When defining multiple columns use ";" (e.g. "ColumnA;ColumnB") </td>
</tr>
<tr>
<td>Excluded_Columns</td>
<td>When defining columns to exclude all columns except the ones specified will be selected from the satellite. When defining multiple columns use ";" (e.g. "ColumnA;ColumnB")</td>
</tr>
<tr>
<td>Historized</td>
<td>Controls how the data in the reference table should be historized. The three allowed values are 'full', 'latest' and 'snapshot'. Further explanation can be found
in the datavault4dbt documentation. (https://github.com/ScalefreeCOM/datavault4dbt/wiki/Reference-Table) </td>
</tr>
<tr>
<td>Group_Name</td>
<td>Defines to which business object group this entry belongs, used for the folder structure of the dbt models as well as the visualization of the entities. </td>
</tr>
</table>

## Example Reference Hub
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>Reference_Hub_Identifier</td>
<td>Target_Reference_table_physical_name</td>
<td>Source_Table_Identifier</td>
<td>Source_Column_Physical_Name</td>
<td>Target_Column_Sort_Order</td>
</tr>

<tr>
<td>RH0001</td>
<td>nation_tpch_rh</td>
<td>SRC0004</td>
<td>N_NATIONKEY</td>
<td>1</td>
</tr>

<tr>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
</tr>

</table>
</div>

## Example Reference Satellite
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>Reference_Satellite_Identifier</td>
<td>Target_Reference_table_physical_name</td>
<td>Source_Table_Identifier</td>
<td>Parent_Table_Identifier</td>
<td>Source_Column_Physical_Name</td>
<td>Target_Column_Sort_Order</td> 
</tr>

<tr>
<td>RS0001</td>
<td>nation_tpch_rs</td>
<td>SRC0004</td>
<td>RH0001</td>
<td>N_COMMENT</td>
<td>1</td>
</tr>

<tr>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
</tr>

</table>
</div>

## Example Reference Table
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>Reference_Table_Identifier</td>
<td>Target_Reference_table_physical_name</td>
<td>Referenced_Hub</td>
<td>Referenced_Satellite</td>
<td>Included_Columns</td>
<td>Excluded_Columns</td> 
<td>Historized</td>
<td>Group_Name</td> 
</tr>

<tr>
<td>R0001</td>
<td>nation_tpch_r</td>
<td>RH0001</td>
<td>RS0001</td>
<td>N_COMMENT</td>
<td></td>
<td>latest</td>
<td>nation</td>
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

</table>
</div>