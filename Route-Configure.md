#   What?

Virtual path is a simple URi config which makes the URL customization very simple and easy.

#   How?

Simply specify the translation parameters in the _RouteConfig.php_ file under _App_Start_

### Too complicated?

Nope! It's pretty simple

## Here is a sample _RouteConfig_ explained

```PHP
<?php
    define("ROUTES", array(
         "default" => ["/", "/", "Home", "Index", "ID"],
        "api" => ["/MyApi/", "/Area/StudentApi/", "Home", "Index", "ID"]
    ));
?>
````
in the api route:
the array simply says

### /MyApi/
Virtual Path: Points to the location of the _controller, models, views_ set of folder with respect to the application root (StartUp.php)

### /Area/StudentApi/
Actual Path: Points to the location of the _controller, models, views_ set of folder with respect to the application root

### Home, Index
This is the default controller and it's method to call when nothing is specified. Example: a simple call to _/MyApi/_ will resolve to _/MyApi/Home/index_

### ID
This allows one query parameter to be passed as part of url without using the query
example: 
```
_/student/details?reg_no=123_

can be written as 

_/student/details/123_

and the reg_no can be accessed as $_GET["ID"]
```
note: ID in routeconfig simply referes to the variable in $_GET to which the value should be assigned.