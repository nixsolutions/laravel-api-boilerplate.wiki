How to make demo app with json api entities:


1. Run script, for copy files 
* for force update files if exists, run with ```bash --force``` option
```bash
 php artisan make:demo
``` 

2. Make changes in this files:

1) config/json-api.php
``` php
 'schemas'          => [
    'defaults' => [
        App\Models\Team::class  => App\JsonApi\Teams\Schema::class,
        App\Models\Skill::class => App\JsonApi\Skills\Schema::class,
        App\Models\Like::class  => App\JsonApi\Likes\Schema::class,
        App\Models\User::class  => App\JsonApi\Users\Schema::class,
       ],
    'v1'       => [],
  ],
```

``` php
 'eloquent-adapter' => [
     'map'     => [
        'teams'  => App\Models\Team::class,
        'skills' => App\Models\Skill::class,
        'likes'  => App\Models\Like::class,
        'users'  => App\Models\User::class,
     ],
     'columns' => [],
],	
```

2) routes/json-api-v1.php

``` php
Route::group(['middleware' => 'auth:api'], function () {
    JsonApi::resource('teams', 'Api\v1\TeamsController');
    JsonApi::resource('skills', 'Api\v1\SkillsController');
    JsonApi::resource('likes', 'Api\v1\LikesController');
    JsonApi::resource('users', 'Api\v1\UsersController');
});
```

3) app/Models/User.php

``` php
/**
 * @return HasMany
 */
 public function teams()
 {
  return $this->belongsToMany(Team::class, 'membership', 'user_id', 'team_id');
 }
```

3. Under vagrant from project root run:
``` bash
php artisan migrate 
php artisan db:seed --class=JsonApiSeeder
```



How to remove demo json api entities:
1. Run script, for remove files:
```bash
 php artisan make:demo-remove
``` 
2. Remove useless data from:
  1) config/json-api.php
  2) routes/json-api-v1.php
  3) app/Models/User.php

3. Under vagrant from project root run:
```bash
  php artisan migrate:rollback --step=8
``` 