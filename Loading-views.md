
### Loading with namespaces

``` php
$view = new View();
$view->addPath('/views_folder', 'Admin');
$content = $view->getContents('Admin::/modules/header');
```