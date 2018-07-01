#   CandyCane

Easy Dev

### Database Connectivity

```php
$db = new AppDbContext();
$db->MyTable->Find("username");
```


### Fast dev

```PHP
class HomeController extends Controller
{
    public function Index()
    {
        $this->View();
    }

    public function Contact()
    {
        $this->View();
    }

    public function MyApiFunc()
    {
        Response::Write("Hello");
    }

    public function About()
    {
        $this->View();
    }
}
```



### Multiple db contexts (debug/release/local/remote)

```JSON
    "DebugContext":{
        "Server" : "localhost",
        "Type" : "mysql",
        "User": "root",
        "Pwd": "",
        "Name" : "mydb"
    }

    "release":{
        "Server" : "remote_ip",
        "Type" : "mysql",
        "User": "remote_user",
        "Pwd": "",
        "Name" : "remote_db"
    }
```

### Virtual Path Enabled

```PHP
    define("ROUTES", array(
         "default" => ["/", "/", "Home", "Index", "ID"],
        "api" => ["/MyApi/", "/Area/StudentApi/", "Home", "Index", "ID"]
    ));
```

