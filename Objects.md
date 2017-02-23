## manage table objects
lets assume you generated a database using following script
``` SQL
CREATE TABLE project(
    ID  INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
    name VARCHAR(30)
);
```
then always call the 'connect()' function before using eORM
``` php
$eORM->connect();
```
you can now create objects using the generated classes
``` php
$project = new project();
```
### insert new object
to insert a new object use the `ìnsert()` method of eORM
``` php
$eORM->insert($project);
```
The object will automaticly obtain a new ID
### delete object
Call `delete` for delete operations
```php
$eORM->delete($project);
```
the object will automaticly be set to null if the operation was
successfull.
### update object
simply call `update` 
``` php
$eORM->update($project)
```

### query for objects
to query objects use the `query` function. 

#### query using object and arrays
This is the most used method to query since it returns objects
and not arrays.
``` php
// search for all projects
$eORM->query(new project,array());


// search after an ID
// you can also pass an instance of the desired class as parameter
$eORM->query($project(),array('ID'=>3));

// search for all objects containing the keyword 'test' in the name
$eORM->query(new project(),array(
    'name'=> array(
        'contains'=>'test'
    )
));

// search for all objects starting with 'tes'
$eORM->query(new project(),array(
    'name'=> array(
        'start'=>'tes'
    )
));

// search for all objects ending with 'est'
$eORM->query(new project(),array(
    'name'=> array(
        'end'=>'est'
    )
));

//You can also combine several attributes
$eORM->query(new project(),array(
    'name'=> array(
        'contains'=>'e'
    ),
    'foo'=> 'bar'
));

// The OR option is also available (as many times in one query as you want)
$eORM->query(new project,array(
    'ID'=>5,
    'OR',
    'name'=>array(
        'end'=>'test'
    ),
    'OR',
    'foo'=>'bar'
));

// you can also specify the column 'col' attribute, the next example 
// will explain why you could need it.
// The col name will always overridde the key name
$query = $eORM->query(new project(),array(
    'crit1'=>array(
        'col'=>'ID',
        'is'=>2
    )
));
// use the 'is' keyword to search for a exact match when using 'col'

// The 'col' key is needed if you want to search for the same column two times
// because the later keys would overwrite the first 
$eORM->query(new project,array(
    'name'=>array(
        'end'=>'test'
    ),
    'name1'=>array(
        'col'=>'name', 
        'contains'=>'new'
    )
));
```
#### query using prepared statements
```php
$eORM->SQLquery(array(
    'sql'=>'SELECT * FROM project WHERE ID=:id',
    ':id'=>3
));
```
Is also possible but it is not recommended since
eORM will execute all querys using bindings and the response will 
contain arrays and not objects of the classes

#### Offset and Limit
There are also two optional offset and limit parameters.
The default values are
- offset: 0
- limit: 100
``` php
$eORM->query(new object(),array(),0,100);
```

The query returns only one object if there is only one result
and an array of objects if there are several results.
### consisteny check
you can also check if an object is consistent
with the database by using the `cons_check` function
``` php
$project = new project();
$project->name = "project";
$eORM->insert($project);

var_dump($eORM->cons_check($project)); // returns true
$project->name = "new name";
var_dump($eORM->cons_check($project)); // returns false
$eORM->update($project);
var_dump($eORM->cons_check($project)); // returns true
```