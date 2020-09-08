Build time-tracker application on rails application framework. First, you’ll create a new Rails application, which will be set up to work with React. 

Create a new Rails application using the new generator. Run the following command in Terminal window:

```
$ rails new time-tracker -d=postgresql -T --webpack=react --skip-coffee
      create
      create  README.md
      create  Rakefile
      create  .ruby-version
.
.
```
<br>
This command creates a new Rails application in a directory named time-tracker, installs the required Ruby and JavaScript dependencies, and configures Webpack.

The flags that are associated with this new generator command:

* The **-d** flag specifies the preferred database engine; PostgreSQL.

* The **-T** flag instructs Rails to skip the generation of test files.

* The **--webpack** instructs Rails to pre-configure for JavaScript with the webpack bundler, in this case specifically for a React application.

* The **--skip-coffee** asks Rails to skip CoffeeScript setup.



