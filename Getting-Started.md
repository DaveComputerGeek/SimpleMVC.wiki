Welcome to the SimpleMVC wiki!

## Installation

1. Download a Zip Archive of the Latest Code
2. Put the ZIP inside a special folder for libraries and frameworks. (Most call it `vendor`)
3. Extract the contents to the folder. You may also delete the ZIP if you wish as it will no longer be needed.

## Loading the Framework

1. Create a file that will serve as the main file where the application starts. (I like to call this `init.php`)
2. Require Once the Auto Load file `require_once __DIR__ . "/vendor/autoload.php";`
3. Create a new Instance of App `$app = new DaveComputerGeek\SimpleMVC\App;`

You are now ready to work on your new application using SimpleMVC. Read the other pages to learn more.