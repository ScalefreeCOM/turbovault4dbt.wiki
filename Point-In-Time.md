### Point In Time *(aka pit)*

This table is all about defining the pit tables that show the historicall connection betwenn satellite entrys in your Data Vault. Here you configure the names of the pits, the names of the columns and where to find them within the source.

## Columns

The following columns are required in the table / worksheet called "pit" inside your metadata: 

<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Explanation</th>
</tr>
<tr>
<td>Pit_Identifier</td>
<td>A globally unique identifier of a pit.  </td>
</tr>
<tr>
<td>Pit_Physical_Table_Name</td>
<td>The name of this pit object. Will be used for naming the generated pit model. </td>
</tr>
<tr>
<td>Tracked_Entity</td>
<td>The globally unique identifier of the tracked hub or link the satellites are attached to. </td>
</tr>
<tr>
<td>Satellite_Identifiers</td>
<td>The globally unique identifier of the tracked satellites. Seperated by a ; </td>
</tr>
<tr>
<td>Snapshot_Model_Name(optional)</td>
<td>The name of the snapshot relation. It needs to be available as a model inside this dbt project.</td>
</tr>
<tr>
<td>Snapshot_Trigger_Column(optional)</td>
<td>The name of the column inside the previously mentioned snapshot relation, that is boolean and identifies the snapshots that should be included in the PIT table.</td>
</tr>
<tr>
<td>Dimension_Key_Name(optional)</td>
<td>The desired name of the dimension key inside the PIT table. Should follow some naming conventions. Recommended is the name of the hashkey with a '_d' suffix.</td>
</tr>
</table>


## Example

See the following example values for each column. In total, they describe the satellite "solution_data_sfdc_lrn_s" from the parent hub "solution_h".
<div align="center" >
<table border="1" cellpadding = "5">

<tr>
<td>Pit_Identifier</td>
<td>Pit_Physical_Table_Name</td>
<td>Tracked_Entity</td>
<td>Satellite_Identifiers</td>
<td>Snapshot_Model_Name</td>
<td>Snapshot_Trigger_Column</td>
<td>Dimension_Key_Name</td>
</tr>

<tr>
<td>P0001</td>
<td>solution_sfdc_bp</td>
<td>H0006</td>
<td>S0001;S0002</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>P0001</td>
<td>solution_sfdc_bp</td>
<td>H0006</td>
<td>S0001;S0002</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
</tr>

<tr>
<td>P0001</td>
<td>solution_sfdc_bp</td>
<td>H0006</td>
<td>S0001;S0002</td>
<td></td>
<td></td>
<td></td>
</tr>
</table>
</div>