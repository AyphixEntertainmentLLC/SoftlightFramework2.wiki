You can load the skin you want by using this command in your controller
```php
$this->skin->load_skin("skin_name");
```

where "skin_name" is the directory name in the application/views/themes path optionally you can also load a page by using 
```php
$this->skin->load_page("page_name");
```

where "page_name is the file name in the application/views/themes/skin_name/pages path

to parse and display the skin simply use this command
```php
$this->skin->show($this);
```

$this is simply a reference to the current controller and does not need to be modified