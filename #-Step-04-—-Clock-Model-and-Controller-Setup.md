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

### Add foreign key into DB schema

```
ActiveRecord::Schema.define(version: 2020_09_08_140759) do

  enable_extension "plpgsql"

  create_table "clocks", force: :cascade do |t|
    t.datetime "clockin"
    t.datetime "clockout"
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

1. Create action, you use ActiveRecord’s create method to create a new user.
2. Add API methods
3. A private method where you whitelisted your controller parameters to prevent wrong or malicious content from getting into your database.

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

Check DB for clock content;

```
2.6.5 :004 > Clock.all
  Clock Load (1.1ms)  SELECT "clocks".* FROM "clocks" LIMIT $1  [["LIMIT", 11]]
 => #<ActiveRecord::Relation []>
2.6.5 :005 >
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