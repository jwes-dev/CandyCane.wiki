#   Factory functions available to handle the database

### ADD($obj)

_returns_
the inserted row id

_description_
Add function adds the object to the database.

_example_
```PHP
$db->Connection_Object->Add($mytablemodel_obj);
```


### Update($obj)

_returns_
true on successful update and false otherwise

_description_
Updates an existing data in the database

_example
```PHP
$db->Connection_Object->Update($mytablemodel_obj);
```


### AddOrUpdate($obj)

_returns_
true on successful execution. false otherwise

_description_
Updates the record corresponding to the object and adds as a new record if such record doesn't exist

_example
```PHP
$db->Connection_Object->AddOrUpdate($mytablemodel_obj);
```


### Remove($obj)

_returns_
true on successful deletion

_description_
Deletes the row corresponding to the object passed by matching the key column

_example_
```PHP
$db->Connection_Object->Remove($mytablemodel_obj);
```


### Find($value)

_returns_
The object corresponding to the record found in the database. If no record is found it returns null

_description_
Finds a record with column _C_ matching a data given by _D_.

If no column is specified, the method automatically matches the value against the primary key column

_example)
```PHP
$obj = $db->Connection_Object->Find($value, $column);
```


### FindWhere(array $query)

_returns_
the first record which matches the specified condition query as an object

_description_
this method allows you to specify more than one column to match for

_example_
```PHP
$obj = $db->Connection_Object->FindWhere(["Name" => "abc", "City", "Chennai"]);
```


### GetRange($start, $length)

_returns_
an iterator to the collection containing the rows from _$start_ to _$start + $length_

_description_
Fetches n records (specified by $length) from the ith record (specified by $start)

_example_
```PHP
$mypage = $db->Connection_Object->GetRange(10, 10);
```

### Table()

_returns_
an iterator to the collection containing the rows in the table

_description_
Fetches the entire table

_example_
```PHP
$mypage = $db->Connection_Object->Table();
```