## Assumptions
* You have composer, laravel, mysql, and npm up and running on your machine.
* You have created a database, user, and password for vault

## Clone the repo
Whether you download, fork or clone it doesn't matter, just get it on your local machine. 

## Create .env file
Your .env file should look something like this: 
```
APP_NAME=Vault
APP_ENV=local
APP_KEY=base64:####SECRETPHRASEHERE###
APP_DEBUG=true
APP_URL=http://vault.test

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=vault_db
DB_USERNAME=vault_user
DB_PASSWORD=vault_password
```

## Set it up
Now that you have the repo, go to your favorite console window, navigate to the newly downloaded vault code base,  and type the following command to get things rolling
```
$ composer install
```
This will install all the required libraries used in vault.

Then, we will want to initialize the database with the tables and data:
```
$ php artisan migrate --seed
```
You now have a user created inside of vault with the credentials ```demo@vault.com : Vault19```

Lastly, you will want to get the css and js compiled with npm: 
```
npm run prod
```
This will compile and version the JS and CSS into your public folder