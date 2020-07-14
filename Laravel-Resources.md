# Installation Steps

`git clone https://github.com/laravel/laravel.git`

`cd laravel`

`copy .env.example .env`

`composer install -vvv --profile`

`php artisan key:generate`

`php artisan vendor:publish`

# Routing
## Web

```
Route::get('/', function () {
    return view('layouts.app');
});
```


## Api

```
Route::post('register', 'RegisterController');
```

```
Route::post('login', 'LoginController');
```

```
Route::get('user/{id?}', 'UserController');
```