### Loading from base path
``` php
$view = new View();
$view->setBasePath('/views_folder');

$content = $view->getContents('/modules/header');
```

### Loading from multiple paths
``` php
$view = new View();
$view->addPath('/views_folder');
$view->addPath('/views_folder_2');

// Seeks in first folder, than in seconds folder
$content = $view->getContents('/modules/header');
```

### Loading with namespaces

``` php
$view = new View();
$view->addPath('/views_folder', 'Admin');
$content = $view->getContents('Admin::/modules/header');
```