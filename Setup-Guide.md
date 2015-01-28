Note: We recommend you to install Teamroq on Linux machines.

## Prerequisites

Teamroq depends on various other systems. Before installing Teamroq, please ensure that you have installed all these required software.

* Rails 4.0.x
* Postgres Database Server( >= 9.3.x)
* Redis
* Memcached(in production)
* ImageMagick
* Nginx


### Installation steps

* Clone the repository into your local machine.
* In the config folder copy contents of database.yml.example to new file 'database.yml'
* In the config folder copy contents of redis.yml.example to new file 'redis.yml'
* In the config folder copy contents of private_pub.yml.example to new file 'private.yml'
* Update your database credentials in database.yml in production section.
* (If you are deploying through capistrano, you can skip this step)Run the following commands to create databases.

`rake db:create db:schema:load RAILS_ENV=PRODUCTION`

* Run the following rake task. It will create application.yml file.This file contains important configurations required for Teamroq.

`bundle exec rake teamroq:install`

### Configuration

* Edit the generated application.yml file.
* It is very important to change application_secret_key_base property in configuration. Run 'rake secret' and copy the generate value to application.yml.
* Copy the installation bin folder location of Imagemagick  to 'image_magick_install_location' key in application.yml file.
* Update your Redis host and port details in production segment in redis.yml.



### Creating Users

1. Use the following command to generate an admin user.

`bundle exec rake teamroq:setup:admin ENV[EMAIL]='user@a.com' ENV[NAME] = 'Tom' ENV[PASSWORD]='foobar123' -e production`

2. Use the following rake task to generate a user.

`bundle exec rake teamroq:setup:user ENV[EMAIL]='user@a.com' ENV[NAME] = 'Tom' ENV[PASSWORD]='foobar123' -e production`


### Starting Teamroq

1. Run the following command to install necessary dependencies.

`bundle install`

2. You can start running Teamroq using foreman. Please see ([here](https://github.com/ddollar/foreman) for installation instructions.

3. Here is the sample configuration for the Procfile.

`web:    bundle exec puma -E production`

`worker: bundle exec rake resque:work QUEUE=* -E production`

`thin:  bundle exec rackup private_pub.ru -s thin -E production`

4. You can use Nginx as webserver. You can find relevant information in web.