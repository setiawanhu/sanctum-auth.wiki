The current authenticated User information retrieved from `accountInfo` scope method which made abstract in `HasAuthInfo` trait. When we're extending AuthModel abstract class to our User model, you have freedom to define the user information to be shown.

example:
```php
...

use Hu\Auth\AuthModel;

...

class User extends AuthModel
{
    ...

    /**
     * Scope a query to get user account information.
     *
     * @param Builder $query
     * @return Builder
     */
    public function scopeAccountInfo(Builder $query)
    {
        return $query->select('id', 'name', 'email');
    }
    
    ...
}
```

By default, we may do a HTTP request to `/auth/user` route to retrieving the user info.