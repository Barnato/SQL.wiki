# Extracting Information About the Structure of Databases & Tables

 Below are commands to extract information about the structure of databases and tables - important for designing queries.

  #### Command to see databases:

`SHOW databases;`

Output Example:

![](C:\Users\mike1\Documents\images/2017/10/show-databases.png)

#### Command to select a database:

`USE database;`

Output Example:

![](C:\Users\mike1\Documents\images/2017/10/use-twitter.png)

#### Command to show tables that make up a database:

`SHOW tables FROM database;`

Output Example:

![](C:\Users\mike1\Documents\images/2017/10/fields.png)

#### Command to return the field names and field types of table:

`SELECT * FROM table;`

Output Example:

![](C:\Users\mike1\Documents\images/2017/10/fields.png)

#### Command to see value types of columns of table:

`SELECT * FROM INFORMATION_SCHEMA.COLUMNS WHERE table_name='tweet';`

![](C:\Users\mike1\Documents\images/2017/10/see-data-types-of-columns-in-a-table.png)
