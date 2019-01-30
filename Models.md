# How to structure your model class

## Models are useful in defining the structure of the database

For a proper construction remember the below rules

- Property name should not contradict an SQL key word
- Use Doc Comment to specify the datatype and the constraints
    ``` PHP
    /** INTEGER
    NOT NULL
    */
    public $Age;
    ```
- Do not include functions inside the models class. If you required to marshall the data create a marshall class or an adapter

## An example of a properly written model

```PHP
class MyTable
{
    /** VARCHAR(255)
    NOT NULL
    */
    public $name;

    /** INTEGER
    */
    public $age;
}
```