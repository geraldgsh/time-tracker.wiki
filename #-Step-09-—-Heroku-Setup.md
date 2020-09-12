### Heroku Setup

```
$ heroku login
heroku: Press any key to open up the browser to login or q to exit:
Opening browser to https://cli-auth.heroku.com/auth/cli/browser/c8c6b705-7da5-4b96-9c58-b11eff16bb1f
heroku: Waiting for login...
Logging in... done
Logged in as ***@***.***

$ heroku create energy-track
Creating energy-track... done
https://energy-track.herokuapp.com/ | https://git.heroku.com/energy-track.git

$ git push heroku feature:master
Enumerating objects: 248, done.
Counting objects: 100% (248/248), done.
Delta compression using up to 8 threads
Compressing objects: 100% (219/219), done.
Writing objects: 100% (248/248), 282.17 KiB | 3.13 MiB/s, done.
Total 248 (delta 79), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
.
.
```

### Other useful heroku commands

```
$ git remote -v
heroku  https://git.heroku.com/energy-track.git (fetch)
heroku  https://git.heroku.com/energy-track.git (push)
origin  https://github.com/geraldgsh/energy-tracker.git (fetch)
origin  https://github.com/geraldgsh/energy-tracker.git (push)
```
```
$ git remote -v
heroku  https://git.heroku.com/energy-track.git (fetch)
heroku  https://git.heroku.com/energy-track.git (push)
origin  https://github.com/geraldgsh/energy-tracker.git (fetch)
origin  https://github.com/geraldgsh/energy-tracker.git (push)

$ heroku apps:destroy
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
 !    WARNING: This will delete react-calculate including all add-ons.
 !    To proceed, type react-calculate or re-run this command with --confirm
 !    myapp

> myapp
Destroying react-rails-time-tracker (including all add-ons)... done

$ sudo apt-get update && sudo apt-get upgrade heroku
[sudo] password for xxxx:
Hit:1 http://archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://security.ubuntu.com/ubuntu xenial-security InRelease [109 kB]
Get:3 https://cli-assets.heroku.com/apt ./ InRelease [2,879 B]
Hit:4 https://deb.nodesource.com/node_8.x xenial InRelease
Get:5 http://archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]
Get:6 https://dl.yarnpkg.com/debian stable InRelease [17.1 kB]
.
.
.

$ heroku apps:rename react-rails-time-tracker --app protected-coast-99868
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
Renaming protected-coast-99868 to react-calculate... done
https://react-calculate.herokuapp.com/ | https://git.heroku.com/react-calculate.git
Git remote heroku updated
 !    Don't forget to update git remotes for all other local checkouts of the
 !    app.
```

### DB migration on Heroku

```
$ heroku run rails assets:precompile
$ heroku run rails db:migrate

Running rails db:migrate on react-rails-time-tracker... starting, run.1143 (Free)
Running rails db:migrate on react-rails-time-tracker... connecting, run.1143 (Free)
Running rails db:migrate on react-rails-time-tracker... up, run.1143 (Free)
D, [2020-09-11T16:19:17.602395 #4] DEBUG -- :    (23.0ms)  CREATE TABLE "schema_migrations" ("version" character varying NOT NULL PRIMARY KEY)
D, [2020-09-11T16:19:17.618859 #4] DEBUG -- :    (12.2ms)  CREATE TABLE "ar_internal_metadata" ("key" character varying NOT NULL PRIMARY KEY, "value" character varying, "created_at" timestamp(6) NOT NULL, "updated_at" timestamp(6) NOT NULL)
D, [2020-09-11T16:19:17.629707 #4] DEBUG -- :    (2.0ms)  SELECT pg_try_advisory_lock(8060784764612748840)
D, [2020-09-11T16:19:17.662292 #4] DEBUG -- :    (1.0ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
I, [2020-09-11T16:19:17.665204 #4]  INFO -- : Migrating to CreateClocks (20200425194512)
== 20200425194512 CreateClocks: migrating ====================================
-- create_table(:Clocks)
D, [2020-09-11T16:19:17.671822 #4] DEBUG -- :    (0.7ms)  BEGIN
D, [2020-09-11T16:19:17.684430 #4] DEBUG -- :    (10.9ms)  CREATE TABLE "clocks" ("id" bigserial primary key, "name" character varying NOT NULL, "ingredients" text NOT NULL, "instruction" text NOT NULL, "image" character varying DEFAULT 'https://raw.githubusercontent.com/do-community/react_rails_Clock/master/app/assets/images/Sammy_Meal.jpg', "created_at" timestamp(6) NOT NULL, "updated_at" timestamp(6) NOT NULL)
   -> 0.0143s
== 20200425194512 CreateClocks: migrated (0.0146s) ===========================

D, [2020-04-26T16:19:17.694583 #4] DEBUG -- :   primary::SchemaMigration Create (0.9ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1) RETURNING "version"  [["version", "20200425194512"]]
D, [2020-04-26T16:19:17.696340 #4] DEBUG -- :    (1.4ms)  COMMIT
D, [2020-04-26T16:19:17.716013 #4] DEBUG -- :   ActiveRecord::InternalMetadata Load (4.9ms)  SELECT "ar_internal_metadata".* FROM "ar_internal_metadata" WHERE "ar_internal_metadata"."key" = $1 LIMIT $2  [["key", "environment"], ["LIMIT", 1]]
D, [2020-04-26T16:19:17.733900 #4] DEBUG -- :    (0.7ms)  BEGIN
D, [2020-04-26T16:19:17.735600 #4] DEBUG -- :   ActiveRecord::InternalMetadata Create (1.0ms)  INSERT INTO "ar_internal_metadata" ("key", "value", "created_at", "updated_at") VALUES ($1, $2, $3, $4) RETURNING "key"  [["key", "environment"], ["value", "production"], ["created_at", "2020-04-26 16:19:17.725799"], ["updated_at", "2020-04-26 16:19:17.725799"]]
D, [2020-04-26T16:19:17.742174 #4] DEBUG -- :    (2.3ms)  COMMIT
D, [2020-04-26T16:19:17.744291 #4] DEBUG -- :    (1.3ms)  SELECT pg_advisory_unlock(8060784764612748840)

```

### DB seed on Heroku

```
$ heroku run rails db:seed

Running rails db:seed on react-rails-time-tracker... starting, run.8075 (Free)
Running rails db:seed on react-rails-time-tracker... connecting, run.8075 (Free)
Running rails db:seed on react-rails-time-tracker... up, run.8075 (Free)
D, [2020-04-26T16:20:07.077894 #4] DEBUG -- :    (1.5ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
.
.
```

```
$ heroku run rails s
 »   Warning: heroku update available from 7.40.0 to 7.42.13.
Running rails s on time-tracky... starting, run.9086 (Free)
Running rails s on time-tracky... connecting, run.9086 (Free)
Running rails s on time-tracky... up, run.9086 (Free)
=> Booting Puma
=> Rails 6.0.3.3 application starting in production
=> Run `rails server --help` for more startup options
Puma starting in single mode...
* Version 4.3.6 (ruby 2.6.5-p114), codename: Mysterious Traveller
* Min threads: 5, max threads: 5
* Environment: production
* Listening on tcp://0.0.0.0:33139
```

```
$ heroku run rake assets:precompile
Running rake assets:precompile on energy-track... starting, run.5172 (Free)
Running rake assets:precompile on energy-track... connecting, run.5172 (Free)
.
.
```

### Update Heroku

```
$ heroku update
heroku: Updating CLI...
heroku: Updating CLI from 7.35.0 to 7.39.5...
```

### Other useful Heroku comman

```
heroku git:remote -a thawing-inlet-61413
set git remote heroku to https://git.heroku.com/thawing-inlet-61413.git
```