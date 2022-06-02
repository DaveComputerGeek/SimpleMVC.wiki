To help keep your application safe, is recommended to separate as much as you can from public access. The files contained within the framework, and most of your custom files, should work fine in a `private` folder of some kind.

## Installation

1. Download a Zip Archive of the Latest Code
2. Put the ZIP inside a special folder for libraries and frameworks. (Most call it `vendor`)
3. Extract the contents to the folder. You may also delete the ZIP if you wish as it will no longer be needed.

## Loading the Framework

1. Create a file that will serve as the main file where the application starts. (I like to call this `init.php`)
2. Require Once the Auto Load file `require_once __DIR__ . "/vendor/autoload.php";`
3. Create a new Instance of App `$app = new DaveComputerGeek\SimpleMVC\App;`

## Opening the Doors to the Public

A quick moment inside your `public` folder, also known as your `Document Root` and is also commonly named `public_html`.

1. Create or Update your `.htaccess` file to be similar to that on the `.htaccess Sample` page.
2. Create or Update your `index.php` file to be similar to that on the `index.php Sample` page.
3. Navigate to your application's web address in a internet browser of your choice. (e.g. `https://simplemvc.local`)

If you are presented with a blank screen in your internet browser, this should mean all is good so far, but you may also want to check your error log file to verify this.

Congratulations! You have now installed and loaded SimpleMVC and allowed internet traffic to it.

Be sure to check out the other pages to learn more.

You are now ready to work on your new application using SimpleMVC. Read the other pages to learn more.