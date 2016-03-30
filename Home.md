Welcome to the Code-Test wiki!

> This application is developed in Laravel Framework 5.1 and Angular JS

----
## Features
 * Bootstrap 3.3.4
 * Angular 1.5
 * jQuery 2.1.4
 * Back-end
       * Manage Authors and Books
       * Manage Books of Authors
 * Front-end
       * CRUD Operations on Authors Module
       * CRUD Operations on Books Module
       * Association of Authors with Books

----

##Requirements

	PHP >= 5.4.0

##How to install
### Step 1: Get the code
#### Option 1: Git Clone


$ git clone https://github.com/agnihotrived/Code-Test.git


#### Option 2: Download the repository

   https://github.com/agnihotrived/Laravel/archive/master.zip

### Step 2: Use Composer to install dependencies
#### Option 1: Composer is not installed globally


$ cd Code-Test

$ curl -s https://getcomposer.org/installer | php

$ php composer.phar install


#### Option 2: Composer is installed globally

$ cd Code-Test

$ composer install

For Complete Reference see [Laravel Installation] 

(https://laravel.com/docs/5.1/installation)


### Step 3: Configure Database

Open the file **app/config/database.php** and edit it to match your local database settings. 

Open **.env** file and edit it to match your local database settings. 

### Step 4: Populate Database
Run the command to create tables:

$ php artisan migrate

**Note:** Run the above command wherever this project has been installed/ downloaded.

see [Laravel Migrations]

(https://laravel.com/docs/5.1/migrations)

## Outside code
* Bootstrap: http://getbootstrap.com/
* jQuery: https://jquery.com/
* AngularJS :https://angularjs.org/


## License

This is a free software distributed under the terms of the MIT license


----
## Thanks
