### This module is used to setup Authentication for the WebApp by connecting to external LOGIN database. 

Consider the following piece of code.

    $webappLogin = new WFA\Auth\CreateLogin("tableName", "databaseName", "username_columnName", "password_columnName"); 


This piece of code setups the login. The parameters given are Login table Name, Login Database Name, username Column Name and password Column Name in the respective order. Put this line of code under index.php.
