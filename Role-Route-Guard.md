## Registering Middleware

To use the role route guard, add `Hu\Auth\Http\Middleware\CheckUserRole` middleware to `App\Http\Kernel` class in `$routeMiddleware` field:

```php
...
namespace App\Http;

use Hu\Auth\Http\Middleware\CheckUserRole;

...

protected $routeMiddleware = [
    ...
    'role' => CheckUserRole::class,
]
...
```

## Set Middleware to the Route
Set the "**role**" middleware to the route by using `role:user_role_name`. For registering multiple role guards to the route, we may use coma separator (,) to separate the the roles `role:user_role,other_role`

examples:
```php
//web.php or api.php

Route::get('/posts', function () {
    return "ok";
})->middleware('role:admin,user');
```

Example above means that the `/posts` only accessible by `admin` / `user` role