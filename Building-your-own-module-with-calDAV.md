```
use Gibbon\Domain\System\ModuleGateway;

if (isActionAccessible($guid, $connection2, '/modules/CalDAV Calendar/obtain_calendar.php') == false) {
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