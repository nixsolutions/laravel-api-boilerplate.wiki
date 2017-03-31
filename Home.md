Welcome to the laravel-api-boilerplate wiki!

How to make demo app with json api entities:

1. Run script, for copy files php artisan make:demo 
2. Make changes in this files:

1) config/json-api.php
config/json-api.php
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
2) database/seeds/DatabaseSeeder.php

 
 use App\Seeds\TeamsTableSeeder;
 use App\Seeds\TeamUsersTableSeeder;
	.....

	public function run()
     {
			.......
          $this->call(TeamsTableSeeder::class);
          $this->call(TeamUsersTableSeeder::class);
      }


3) app/Models/User.php

	/**
      * @return HasMany
      */
     public function teams()
     {
         return $this->belongsToMany(Team::class, 'membership', 'user_id', 'team_id');
     }


4) routes/json-api-v1.php

  Route::group(['middleware' => 'auth:api'], function () {
      JsonApi::resource('teams', 'Api\v1\TeamsController');
      JsonApi::resource('skills', 'Api\v1\SkillsController');
      JsonApi::resource('likes', 'Api\v1\LikesController');
      JsonApi::resource('users', 'Api\v1\UsersController');
  });


5) database/migrations/{data}_remove_role_field.php

	public function up()
    {
        Schema::table('membership', function (Blueprint $table) {
            $table->dropColumn('role');
        });
    }

	public function down()
    {
        Schema::table('membership', function (Blueprint $table) {
            $table->string('role');
        });
    }
3. Under vagrant from project root $ php artisan migrate && php artisan db:seed