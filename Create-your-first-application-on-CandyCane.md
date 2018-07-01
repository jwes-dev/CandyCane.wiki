#   Create your first application on CandyCane

Creating a web application is pretty simple on CandyCane

To keep it simple let's start with a student management

Run the below code in the SQL database
```SQL
CREATE TABLE Students(
    StudentId VARCHAR(50) PRIMARY KEY,
    Name VARCHAR(150) NOT NULL,
    Course VARCHAR(50),
    Email VARCHAR(150)
);
```
now that our table is ready let's start by setting database connection.

In the App.config.json file set the appropriate values for the variables under DefaultDb.

example

```JSON
"DefaultDb":{
        "Server" : "localhost",
        "Type" : "mysql",
        "User": "root",
        "Pwd": "",
        "Name" : "student_db"
    }
```


Next we need to specify the tables that you'll be using in this Application

Under the Models folder find the AppDbContext.php file

It'll look something like this
```PHP
class AppDbContext extends DbContext
{
    public function __construct()
    {
        $this->__Initialize(Application::$AppData->DefaultDb);
    }
}
```

now add your table into this context by simply declaring the table as a protected variable. Your AppDbContext.php will now look like this

```PHP
class AppDbContext extends DbContext
{
    protected $Students; // this is our table

    public function __construct()
    {
        $this->__Initialize(Application::$AppData->DefaultDb);
    }
}
```

## Now let's start creating the pages

Under the _Controllers_ folder add a new file named _StudentsController.php_
Then copy the below code onto the file

 ```PHP
 // Controllers/StudentsController.php

 class StudentsController extends Controller
 {
     public function Create()
     {
         $this->View();
     }

     public function SaveCreate()
     {
         $db = new AppDbContext();
         $form = $this->get_POST(new Students());
         $db->Students->Add($form);
         Response::Redirect("~/Students/Details/".$form->StudentId);
     }

     public function Details()
     {
         $db = new AppDbContext();
         $student = $db->Students->Find($_GET["ID"]);
         if($student == null)
         {
            Response::SetStatusCodeResult(502, "Bad Gateway");
            exit;
         }
         $this->ViewBag->Student = $student;
         $this->View();
     }

 }
 ```

 Now that your simple controller is ready let's go ahead and create the views

 Under the _Views_ folder create a new folder called Students.
 Now create two files - _Create.php_ and _Details.php_

Copy the below codes onto the respective files

_Create.php_

```HTML
<form action="/action_page.php">
    <div class="form-group">
        <label for="StudentId">StudentId</label>
        <input type="text" class="form-control" id="StudentId" placeholder="Student Id" name="StudentId">
    </div>
    <div class="form-group">
        <label for="Name">Name</label>
        <input type="text" class="form-control" id="Name" placeholder="Student Name" name="Name">
    </div>
    <div class="form-group">
        <label for="Course">Course</label>
        <input type="text" class="form-control" id="Course" placeholder="Course" name="Course">
    </div>
    <div class="form-group">
        <label for="Email">Email</label>
        <input type="email" class="form-control" id="Email" placeholder="Email" name="Email">
    </div>
    <button type="submit" class="btn btn-default">Submit</button>
</form>
```

_Details.php_

```PHP
<div>
<dl>
    <dt>Registration Number</dt>
    <dd><?=$this->ViewBag->Student->StudentId?></dd>

    <dt>Name</dt>
    <dd><?=$this->ViewBag->Student->Name?></dd>

    <dt>Course</dt>
    <dd><?=$this->ViewBag->Student->Course?></dd>

    <dt>Email</dt>
    <dd><?=$this->ViewBag->Student->Email?></dd>
<dl>
</div>
```


# Now before we test the application we need to set the configuration.

Since we already set the database values in the App.config.json. we only need to set noe more value.

Set the _AppPath_ to your application folder with respect to the root of the server.


if your application is hosted at _localhost/Apps/MyApp_ set _Apppath_ to _/Apps/MyApp_
```JSON
{
    "AppPath": "/Apps/MyApp",
    
    "DefaultDb":{
        "Server" : "localhost",
        "Type" : "mysql",
        "User": "root",
        "Pwd": "",
        "Name" : "student_db"
    }
}
```

#   That's it!!!

####  Type _localhost/Apps/MyApp_ in your browser to access your application