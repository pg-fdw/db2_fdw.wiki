### Importing Foreign Schema ###
The general sequence in mind is:
1. Check the Schema provided exists in the foreign database
2. Obtain a list of all the names of tables / views that need to be imported based on the provided limitations
3. For each table run a describe query to obtain all of the columns and their specifications
4. Compile the appropriate CREATE FDW TABLE ddl from that information

### Why that change? ###
Today on every query against a FDW table the code first runs a db2Describe command, that is accessing the table to obtain the current structure of the table. By design that must not change whilst the table was last imported as a FDW table.
It is way more efficient to store the necessary descriptive values per column in its FDW options and build the tablestructure from that information instead of accessing the remote system all the time.
