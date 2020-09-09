## Clock Model Setup

Create a clock model and controller. The clock model will represent the database table that will hold timestamps on when user clock in and out while the controller will receive and handle requests to create clock entries.

Start by creating a clock model by using the generate model sub command provided by Rails and by specifying the name of the model along with its columns and data types.

###  Build a User model and migrate it to the database.

Clock data consist of clockin and clockout columns

```
$ rails generate model Clock clockin clockout
      invoke  active_record
      create    db/migrate/20200908140759_create_clocks.rb
      create    app/models/clock.rb
```

### Edit clock model file

```ruby
app/models/clock.rb

class User < ApplicationRecord
  belongs_to :user
  validates :clockin, presence: true
  validates :clockout, presence: true
end
```

Stop DB services and follow steps to add foreign key as shown below

### Generate new DB table to associate clocks to user via migration

```
$ rails g migration add_user_id_to_clocks user:references
      invoke  active_record
      create    db/migrate/20200909100122_add_user_id_to_clocks.rb
```

### Migrate associated DB tables

```
$ rails db:migrate
== 20200909100122 AddUserIdToClocks: migrating ================================
-- add_reference(:clocks, :user, {:null=>false, :foreign_key=>true})
   -> 0.1852s
== 20200909100122 AddUserIdToClocks: migrated (0.1858s) =======================
```

### Ensure newly migrated DB file is as below

```
db/migrate/timestamp_add_user_id_to_clocks.rb

class AddUserIdToClocks < ActiveRecord::Migration[6.0]
  def change
    add_reference :clocks, :user, null: false, foreign_key: true
  end
end
```

### Add foreign key into DB schema

```
ActiveRecord::Schema.define(version: 2020_09_08_140759) do

  enable_extension "plpgsql"

  create_table "clocks", force: :cascade do |t|
    t.string "clockin"
    t.string "clockout"
    t.datetime "created_at", precision: 6, null: false
    t.datetime "updated_at", precision: 6, null: false
    t.bigint "user_id", null: false
    t.index ["user_id"], name: "index_clocks_on_user_id" 
  end

  create_table "users", force: :cascade do |t|
    t.string "name"
    t.string "role"
    t.datetime "created_at", precision: 6, null: false
    t.datetime "updated_at", precision: 6, null: false
  end
  add_foreign_key "clocks", "users"
end
```
Drop, create, reset and migrate database below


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

```
$ rails db:migrate
== 20200908140759 CreateClocks: migrating =====================================
-- create_table(:clocks)
   -> 0.0584s
== 20200908140759 CreateClocks: migrated (0.0590s) ============================
```

### Generate clocks controller

```
$ rails generate controller api/v1/clocks index create show -j=false -y=false --skip-template-engine --no-helper
      create  app/controllers/api/v1/clocks_controller.rb
       route  namespace :api do
  namespace :v1 do
    get 'clocks/index'
    get 'clocks/create'
    get 'clocks/show'
  end
end
      invoke  assets
      invoke    scss
```

In this command, you created a `Clocks` controller in an api/v1 directory with an index, create, and show action. The index action will handle fetching all your clock entries, the create action will be responsible for creating new clocks and the show action will fetch a single clock entry.

You also passed some flags to make the controller more lightweight, including:

`-j=false` which instructs Rails to skip generating associated JavaScript files.
`-y=false` which instructs Rails to skip generating associated stylesheet files.
`--skip-template-engine`, which instructs Rails to skip generating Rails view files, since React is handling your front-end needs.
`--no-helper`, which instructs Rails to skip generating a helper file for your controller.

### Add methods

1. Create action, you use ActiveRecord’s create method to create a new clock entry.
2. Add API POST and GET methods
3. A private method where you whitelisted your controller parameters to prevent wrong or malicious content from getting into your database.
4. Since there'll be one user, all clock entries will be associated to that user.

```ruby
app/controllers/v1/clocks_controller.rb

class Api::V1::ClocksController < ApplicationController
  before_action :set_current_user

  def set_current_user
    User.first = current_user    
  end

  def index
    @clocks = Clock.all
    if @clocks
      render json: {
        code: 200,
        data: Clock.all.as_json
      }
    else
      render json: @clocks.errors
    end
  end

  def create
    @clock = current_user.clocks.build(clock_params)
    if @clock.save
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

  def show
    @clock = Clock.find(params[:id])
    if @clock
      render json: {
        code: 200,
        data: @clock.as_json
      }
    else
      render json: @clock.errors
    end
  end

  def list_clocks_by_user
    @clocklist = Clock.where(user_id: params[:id])
    if @clocklist
      render json: {
        code: 200,
        data: @clocklist.as_json
      }
    else
      render json: @clocklist.errors
    end
  end

  def list_clock
    @clock = Clock.find_by(user_id: params[:user_id], id: params[:id])
    if @clock
      render json: {
        code: 200,
        data: @clock.as_json
      }
    else
      render json: @clock.errors
    end
  end

  private

  def clock_params
    params.require(:clock).permit(
      :clockin
      :clockout,
    )
  end
end
```


### Test Clock model and controller

Enter rails console;

```
$ rails console
Running via Spring preloader in process 11306
Loading development environment (Rails 6.0.3.2)
2.6.5 :001 >
```

#### Check DB for user content;

```
2.6.5 :003 > User.all
  User Load (1.2ms)  SELECT "users".* FROM "users" LIMIT $1  [["LIMIT", 11]]
 => #<ActiveRecord::Relation []>
2.6.5 :005 >
```

#### Create a user using console commands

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

Using [Postman](https://www.postman.com/) software, perform GET request for first entry in user table with'

*`GET http://localhost:3000/api/v1/users/1`*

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

#### Check DB for clock content;

```
2.6.5 :013 > Clock.all
  Clock Load (1.1ms)  SELECT "clocks".* FROM "clocks" LIMIT $1  [["LIMIT", 11]]
 => #<ActiveRecord::Relation []>
2.6.5 :014 >
```

#### Create a clock entry using console commands

```
2.6.5 :014 > Clock.create(user_id: 1, clockin: '09:00AM', clockout: '12:00PM')
   (2.5ms)  BEGIN
  User Load (1.5ms)  SELECT "users".* FROM "users" WHERE "users"."id" = $1 LIMIT $2  [["id", 1], ["LIMIT", 1]]
  Clock Create (2.3ms)  INSERT INTO "clocks" ("clockin", "clockout", "created_at", "updated_at", "user_id") VALUES ($1, $2, $3, $4, $5) RETURNING "id"  [["clockin", "09:00AM"], ["clockout", "12:00PM"], ["created_at", "2020-09-09 08:24:25.468226"], ["updated_at", "2020-09-09 08:24:25.468226"], ["user_id", 1]]
   (146.5ms)  COMMIT
 => #<Clock id: 2, clockin: "09:00AM", clockout: "12:00PM", created_at: "2020-09-09 08:24:25", updated_at: "2020-09-09 08:24:25", user_id: 1>
2.6.5 :015 >
```

Using console, check for first clock entry

```
2.6.5 :015 > Clock.all
  Clock Load (2.3ms)  SELECT "clocks".* FROM "clocks" LIMIT $1  [["LIMIT", 11]]
 => #<ActiveRecord::Relation [#<Clock id: 2, clockin: "09:00AM", clockout: "12:00PM", created_at: "2020-09-09 08:24:25", updated_at: "2020-09-09 08:24:25", user_id: 1>]>
2.6.5 :016 >
```

### Test clock API

Using [Postman](https://www.postman.com/) software, perform GET request for first entry in clock table

*`GET http://localhost:3000/api/v1/clock/user/1`*

```json
{
    "code": 200,
    "data": {
        "id": 2,
        "clockin": "09:00AM",
        "clockout": "12:00PM",
        "created_at": "2020-09-09T08:24:25.468Z",
        "updated_at": "2020-09-09T08:24:25.468Z",
        "user_id": 1
    }
}
```

*`GET http://localhost:3000/api/v1/user/1/clock/2`*

```json
{
    "code": 200,
    "data": {
        "id": 2,
        "clockin": "09:00AM",
        "clockout": "12:00PM",
        "created_at": "2020-09-09T08:24:25.468Z",
        "updated_at": "2020-09-09T08:24:25.468Z",
        "user_id": 1
    }
}
```

#### Post new clock entry

Using [Postman](https://www.postman.com/) software, perform POST request for second entry in clock table

*`POST http://localhost:3000/api/v1/clocks`*

With the following JSON;

```json
{
    "clockin": "02:00PM",
    "clockout": "06:00PM"
}
```

Every clock entry will be associated to first user.

Using console, check for second clock entry

```
2.6.5 :005 > Clock.second
  Clock Load (1.0ms)  SELECT "clocks".* FROM "clocks" ORDER BY "clocks"."id" ASC LIMIT $1 OFFSET $2  [["LIMIT", 1], ["OFFSET", 1]]
 => #<Clock id: 2, clockin: "02:00PM", clockout: "06:00PM", created_at: "2020-09-09 10:17:00", updated_at: "2020-09-09 10:17:00", user_id: 1>
2.6.5 :006 >
```