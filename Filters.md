#   Filters

Filters are a great way to filter your request before it even starts to work on the page.

For example let's say you want to check if an user is in logged in before allowing access to certain file or controller. In this case normally you'll have to write a code at the first line inside the function. This could make your code messy and confusing. You'll also have to re-write this code into all your functions.

Using a Filters you can easily do this job by simply writing a couple of lines.

Here is a simple filter example

```PHP
class AuthFilter extends Filters
{
    public function OnBeforeExecute($args = null)
    {
        if(session_status() === PHP_SESSION_ACTIVE)
            Response::SetStatusCodeResult(401, "Unauthorized");
        return;
    }
}
```

The OnBeforeExecute is invoked before the page is created

### You can use it in the your controller simply by writing a DocComment
```PHP
/** FILTERS
Auth
*/
class MyController extends Controller
{
    public function MyPage()
    {
        $this->View();
    }
}
```

_You can also do the same for individual methods_


But let's say you want to have some arguements in the filter.
Perhaps you want to allow filter based on different arguements for different methods

The filter allows that too.

Here is an example

```PHP
class AuthFilter extends Filters
{
    public function OnBeforeExecute($args)
    {
        if(session_status() === PHP_SESSION_ACTIVE)
            if($_SESSION["ROLE] != $args)
                Response::SetStatusCodeResult(401, "Unauthorized");
        return;
    }
}
```
```PHP
class MyController extends Controller
{
    /** FILTERS
    Auth ["Admin"]
    */
    public function Control()
    {
        $this->View();
    }

    /** FILTERS
    Auth ["Employee"]
    */
    public function Worker()
    {
        $this->View();
    }
}
```

Here only the Admin will be allowed to access the Control page while only the employee will be allowed to access the Worker page