# Data model

CommonsLabInventory is built upon the services, API and data storage that CartoDB provides.

* Public STIP Commons Lab account: https://inventory.cartodb.com/
  * public projects: https://inventory.cartodb.com/tables/database_federal_citizen_science/public

<table>
<tr><th>Table</th><th>Visibility</th><th>Description</th></tr>
<tr><td>projects in revision</td><td>Private</td><td>Stores data sent by using "Add form".</td></tr>
<tr><td>database_federal_citizen_science</td><td>Public</td><td>After CommonsLab team refines the data in "projects in revision" table, they are moved to this one to make them public.</td></tr>
<tr><td>properties</td><td>Private</td><td>Stores categories ("project topic", "agency sponsor", "agency partner", "geographic scope", etc) and their valid values. It is used to populate main page filters and the insert form components.</td></tr>
</table>