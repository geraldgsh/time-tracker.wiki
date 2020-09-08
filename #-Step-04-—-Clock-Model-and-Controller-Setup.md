## Clock Model Setup

Create a clock model and controller. The clock model will represent the database table that will hold timestamps on when user clock in and out while the controller will receive and handle requests to create clock entries.

Start by creating a clock model by using the generate model sub command provided by Rails and by specifying the name of the model along with its columns and data types.

###  Build a User model and migrate it to the database.

Clock data includes


```
$ rails generate model Clock clockin:datetime clockout:datetime
      invoke  active_record
      create    db/migrate/20200908140759_create_clocks.rb
      create    app/models/clock.rb
```

### Edit user model file

```ruby
app/models/user.rb

class User < ApplicationRecord
  belongs_to :user
  validates :clockin, presence: true
  validates :clockout, presence: true
end
```

```
$ rails db:migrate
== 20200908140759 CreateClocks: migrating =====================================
-- create_table(:clocks)
   -> 0.0584s
== 20200908140759 CreateClocks: migrated (0.0590s) ============================
```

### Other useful Rails DB Commands

```
rails db:drop
Dropped database 'time_tracker_development'
Dropped database 'time_tracker_test'

$ rails db:create
Created database 'time_tracker_development'
Created database 'time_tracker_test'

$ rails db:reset
Dropped database 'time_tracker_development'
Dropped database 'time_tracker_test'
Created database 'time_tracker_development'
Created database 'time_tracker_test'
```

### Generate users controller

```
$ rails generate controller api/v1/users index create show -j=false -y=false --skip-template-engine --no-helper
      create  app/controllers/api/v1/users_controller.rb
       route  namespace :api do
  namespace :v1 do
    get 'users/index'
    get 'users/create'
    get 'users/show'
  end
end
      invoke  assets
      invoke    scss
```

In this command, you created a `Users` controller in an api/v1 directory with an index, create, and show action. The index action will handle fetching all your users, the create action will be responsible for creating new users and the show action will fetch a single user.

You also passed some flags to make the controller more lightweight, including:

`-j=false` which instructs Rails to skip generating associated JavaScript files.
`-y=false` which instructs Rails to skip generating associated stylesheet files.
`--skip-template-engine`, which instructs Rails to skip generating Rails view files, since React is handling your front-end needs.
`--no-helper`, which instructs Rails to skip generating a helper file for your controller.

### Add methods

1. Create action, you use ActiveRecord’s create method to create a new user.
2. Add API methods
3. A private method where you whitelisted your controller parameters to prevent wrong or malicious content from getting into your database.

```ruby
app/controllers/v1/users_controller.rb

class Api::V1::UsersController < ApplicationController
  def create
    @user = User.new(user_params)
    if @user.save
      render json: {
        code: 200
      }
    else
      render json: {
        code: 400,
        errors: @user.errors.messages
      }
    end
  end

  def index
    @users = User.all
    if @users
      render json: {
        code: 200,
        data: User.all.as_json
      }
    else
      render json: @users.errors.messages
    end
  end

  def find_user
    @users = User.all
    @users = User.find(params[:id])
    if @users
      render json: {
        code: 200,
        data: @users.as_json
      }
    else
      render json: @users.errors.messages
    end
  end

  def destroy; end

  private

  def user_params
    params.require(:user).permit(
      :name,
      :role,
    )
  end
end
```

### Add routes

```ruby
/config/routes.rb

Rails.application.routes.draw do
  namespace :api do
    namespace :v1 do
      resources :users, only: [:create, :index]
      get 'users/:id', to: 'users#find_user'
    end
  end
end
```

### Test User model and controller

Enter rails console;

```
$ rails console
Running via Spring preloader in process 11306
/home/ggoh/.rvm/gems/ruby-2.6.5/gems/spring-2.1.1/lib/spring/application.rb:204: warning: Insecure world writable dir /home/ggoh/.rvm/gems/ruby-2.6.5/bin in PATH, mode 040777
Loading development environment (Rails 6.0.3.2)
2.6.5 :001 >
```

Check DB for user content;

```
2.6.5 :002 > User.all
  User Load (1.2ms)  SELECT "users".* FROM "users" LIMIT $1  [["LIMIT", 11]]
 => #<ActiveRecord::Relation []>
2.6.5 :003 >
```

Create a user using console commands

```
2.6.5 :003 > User.create(name:"Nathan Cole", role:"Mercenary")
   (2.3ms)  BEGIN
  User Create (1.6ms)  INSERT INTO "users" ("name", "role", "created_at", "updated_at") VALUES ($1, $2, $3, $4) RETURNING "id"  [["name", "Nathan Cole"], ["role", "Mercenary"], ["created_at", "2020-09-08 13:34:31.211980"], ["updated_at", "2020-09-08 13:34:31.211980"]]
   (55.5ms)  COMMIT
 => #<User id: 1, name: "Nathan Cole", role: "Mercenary", created_at: "2020-09-08 13:34:31", updated_at: "2020-09-08 13:34:31">
```

Using console, check for first user entry

```
2.6.5 :004 > User.first
  User Load (1.2ms)  SELECT "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT $1  [["LIMIT", 1]]
 => #<User id: 1, name: "Nathan Cole", role: "Mercenary", created_at: "2020-09-08 13:34:31", updated_at: "2020-09-08 13:34:31">
2.6.5 :005 >
```

### Test user API

Using [Postman](https://www.postman.com/) software, perform GET request for first entry in user table

```
{
    "code": 200,
    "data": {
        "id": 1,
        "name": "Nathan Cole",
        "role": "Mercenary",
        "created_at": "2020-09-08T13:34:31.211Z",
        "updated_at": "2020-09-08T13:34:31.211Z"
    }
}
``` 