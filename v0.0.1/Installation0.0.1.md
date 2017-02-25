# Installation
eORM will install itself with or without a existing database,
but it is recommended to create the database using eORM
## database rules
1. alway add an autoincrement ID column
1. never add a column named `sql`

## Config.ini
There is a configuration file called config.ini inside the ORM Folder.
``` ini
; INFO: All path are written without a ending slash

[db]
; specify driver in drivers folder (usually sqlite)
driver='eORM_db_sqlite'

; general Information (not required for sqlite)
hostname='%%'
username='%%'
password='%%'

; --------- case SQLlite
path='C:\workspace\eORM\database\db.db' ; full Path 

[model]
; Folder where dynamicaly created classes are saved in
folder="C:\workspace\eORM\model"
; database script location
script="C:\workspace\eORM\database\dbscript.sql"
```
specify this file so it fits your needs

## Install database
After the creating the script and  configuring the config file, 
create a new php script and call `install` on a eORM object.
``` php
require('libs/eORM/eORM.php');
$data = new eORM();
$data->install(true); 
// The parameter specifies wether the database need to be created
```
The function will automaticly generate all table classes in the 
specified folder.

You can also pass a SQL script as optional second parameter. 
``` php
require('libs/eORM/eORM.php');
$data = new eORM();
$data->install(true,'CREATE TABLE.....');
```