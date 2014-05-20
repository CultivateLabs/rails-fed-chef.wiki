The following is a walkthrough of the process of restoring a Postgres DB from a .sql backup file. This method does not involve dropping (drop database ...) and recreating (rake db:create) the database, which may or may not work depending on assigned permissions, but instead works within the permissions set up and assigned by the rails-chef app.

#### Transfer DB file to remote instance
    Local:$ scp /local/file/location/database_dump_file.sql deploy@instance_address:/home/deploy/database_dump_file.sql

#### Stop the app
    Local:$ cap instance_name deploy:stop

##### _Not shown: SSH into remote server and navigate to app directory_
#### Become postgres user
    ubuntu@remote:$ sudo su
    root@remote:$ su postgres

#### Log into PSQL and list databases
    postgres@remote:$ psql
    postgres=# \list

#### Connect to database and drop the public schema
    postgres=# \c database_to_connect_to
    database_to_connect_to=# drop schema public cascade;
    database_to_connect_to=# create schema public;

#### Load the backup sql file into database (where /home/deploy/database_dump_file.sql is path of file)
    postgres@remote:$ psql < /home/deploy/database_dump_file.sql

#### Migrate database
    ubuntu@remote:$ RAILS_ENV=environment_name bundle exec rake db:migrate

#### Start the app
    Local:$ cap instance_name deploy:start