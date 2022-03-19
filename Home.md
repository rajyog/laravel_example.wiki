### Welcome to the laravel_example wiki!

**Set Up Laravel Project**<br>
`composer create-project laravel/laravel:^8.0 example-app`<br>
`cd example-app`<br>

**Set Up Database Details in ENV**<br>
DB_CONNECTION=mysql<br>
DB_HOST=127.0.0.1<br>
DB_PORT=3306<br>
DB_DATABASE=example-app<br>
DB_USERNAME=root<br>
DB_PASSWORD=root<br>

`php artisan serve`<br>

**Migrate Default Database**<br>
`php artisan migrate`<br>
* failed_jobs<br>
* migrations<br>
* password_resets<br>
* users<br>

**Laravel Authentication**<br>
Install Laravel UI<br>
`composer require laravel/ui`<br>
Step up Auth Scaffolding<br>
`php artisan ui bootstrap --auth`<br>
`php artisan ui vue --auth`<br>
`php artisan ui react --auth`<br>

**Run npm install && npm run dev command**<br>
`npm install && npm run dev`<br>


