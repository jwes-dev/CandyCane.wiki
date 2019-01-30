#   Creating the database

### If you have been writing your models with all filters specified then creating a database is as simple ass executing a command.

The CORE provides functionalities to make your development easier and faster.

To crate the tables in the AppDbContext you would type somethign like this

``` shell
php GENDb.php ../Models/AppDbContext.php AppDbContext
```

to see the commands being executed you can use _-verbose_

``` shell
php GENDb.php ../Models/AppDbContext.php AppDbContext -verbose
```