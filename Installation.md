### Prerequisites:

* [node & npm](https://www.npmjs.com/get-npm) installed locally
* fresh [laravel 6](https://laravel.com/docs/6.x/installation) project

### Install package with composer and publish assets
- `cd` into your laravel project root directory
- `composer require wheelmaker/laravue-spa`
- `php artisan vendor:publish --tag=laravue-spa`

### Append the following code to the resources/js/app.js file:

    import Vue from "vue"
    import { VueOptions, menu, drawerMenu } from "./laravue"

    var app = new Vue({
      ...VueOptions
    })

    app.$store.commit("fill", { menu, drawerMenu, ...initData })

### Use Laravel's built in authorization scaffolding:

- `composer require laravel/ui`
- `php artisan ui:auth`
- `php artisan migrate`

### Add laravue-spa npm package:

- `npm install laravue-spa-np`

### Install npm packages and compile for dev:

- `npm install`
- `npm run dev`

### Comment or delete the default route in /routes/web.php:

> :warning: note: this is your laravel project's root level `/routes/web.php` file

    // Route::get('/', function () {
    //     return view('welcome');
    // });

Woo hoo! You should now have a Laravue Spa instance up and running, similar to
https://laravue-spa.wheelmaker.dev