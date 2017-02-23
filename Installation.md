## configuration
### usage rules
1. never change a dynamicaly created file
1. always add an 'ID' autoincrement column in all tables
1. never add a column named 'sql' in a table

eORM will warn about other mistakes.


There is a configuration file called config.ini inside the ORM Folder.
``` ini
; INFO: All path are written without a last slash

[folders]
; Folder where dynamicaly created classes are saved
models="C:\xampp\htdocs\model"

[database]
; database location (full OS Path recommended)
db="C:\xampp\htdocs\database\db.db"
; database script location
dbscript="C:\xampp\htdocs\database\sql\database.sql"

[admin_password]
; aministratorPassword for direct database operations
admin_password=testPW

[requisites]
; only needed for DB dump and import.  
; leave emtpy if in system variables
sqlite_path="C:\Program Files (x86)\sqlite\sqlite3.exe"
```
you can change the file so it fits your needs. 
After the configuring the file, create a new php script and
call `DBinstallation` on a eORM object.
``` php
require('libs/eORM/eORM.php');
$data = new eORM();
$data->DBinstallation();
```
The function will ask you for the eORM password and 
will automaticly generate all table classes in the desired
folder.

You can also pass a SQL script as parameter. This is not recommended
because it will skip the password check, you'll have to pass the
script everytime executing the installation process, the script
will always override the existing databases, there is no
HTML output to check the status of the operations and the 
function won't check each operations success.