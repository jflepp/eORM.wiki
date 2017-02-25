# update objects
call `update` with an object as parameter 
``` php
$eORM->update($project)
```

you can also check the status of an object
using the `check` function
``` php
$project = new project();
$project->name = "old name";

$eORM->check($project); //returns true

$project->name "new name";
$eORM->check($project); //returns false

$eORM->update($project)
$eORM->check($project); //returns true
```