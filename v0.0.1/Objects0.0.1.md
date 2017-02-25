# working with objects
lets asume you generated a database using following script
``` SQL
CREATE TABLE project(
    ID  INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
    name VARCHAR(30)
);
```
use the 'connect()' function to load the classes
``` php
$eORM->connect();
```
you can now create objects using the generated classes
``` php
$project = new project();
```

## __set_state()
The magic __set_state() function is also implemented in the classes.

pass an array using the index as member
``` php
$project = project::__set_state('name'=>'testproject')
// or 
$project = project::__set_state('ID'=>3,'name'=>'testproject')
```
