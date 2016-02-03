# Data model

CommonsLabInventory is built upon the services, API and data storage that CartoDB provides.

* Public STIP Commons Lab account: https://inventory.cartodb.com/

<table>
<tr><th>Table</th><th>Visibility</th><th>Description</th><th>URL endpoint</th></tr>
<tr><td>staging projects</td><td>Private</td><td>Stores data sent by using "Add form".</td><td>-</td></tr>
<tr><td>public projects</td><td>Public</td><td>After CommonsLab team refines data in "staging projects" table it is sent to this one, to make it public.</td><td>https://inventory.cartodb.com/tables/database_federal_citizen_science/public</td></tr>
<tr><td>metadata</td><td>Private</td><td>Stores categories ("project topic", "agency sponsor", "agency partner", "geographic scope", etc) and their valid values. It is used to populate main page filters and the insert form components.</td><td></td></tr>
</table>