# Building your own module
## Prerequisites
* A working version of [gibbonedu/core](https://github.com/GibbonEdu/core) 
* The latest version of [thefudgeishot/module-calDAV](https://github.com/thefudgeishot/module-calDAV)
* Some knowledge of PHP
* Time
* A goal

## The first steps
To make a gibbon module you must first create a project, this can be generated on github from [powertashton/Gibbon-Starter-Module](https://github.com/powertashton/Gibbon-Starter-Module). 

## Step two
Edit your `manifest.php` with all the relevant details and comment out any aspect you aren't using(hook, actiontable, etc)

## Step three
Move your module folder and core module inside `modules/` of your **testing/development** gibbon installation and ensure it installs correctly. 

## Step four
From here its all about coding what you want to make, just like any file within gibbon it is essential that you do a permission check to ensure the user has access to the file. For this particular calDAV module it is important that you also check that the core module is installed. This can be easily done at the start of your code with the code snippet below.
  
```php
use Gibbon\Domain\System\ModuleGateway;

if (isActionAccessible($guid, $connection2, '/modules/[your module name]/[your script name].php') == false) {
    // Access denied
    $page->addError(__('You do not have access to this action.'));
} else {
    $moduleGateway = $container->get(ModuleGateway::class);
    $modules = $moduleGateway->selectBy(['name' => 'calDAV'])->fetch();
    if ($modules == false || $modules['active'] == 'N') {
        // Core module not installed
        $page->addError(sprintf(__('Module is not installed or active, please follow the instructions and install the core module <a href="https://github.com/thefudgeishot/module-calDAV">here</a>.')));
    } else{
        // Core Module installed, proceed!

    }
}
```