# Query objects
to query objects use the `query` function. 

## basic querying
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
## manual query
```php
$eORM->database->query(array(
    'sql'=>'SELECT * FROM project WHERE ID=:id',
    ':id'=>3
));
```
Is also possible but it is not recommended since
eORM already executes all querys using bindings and the response will 
contain arrays and not objects of the classes

```php
$eORM->database->script('SELECT * FROM project WHERE ID=3'));
```
Is a possibility too but really isn't required;

## Offset and Limit
There are also two optional offset and limit parameters.
The default values are
- offset: 0
- limit: 100
``` php
$eORM->query(new object(),array(),0,100);
```