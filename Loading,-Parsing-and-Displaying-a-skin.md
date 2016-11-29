To start with simply add a skin to your ```application/views/themes``` directory where the directory name is the name of the skin and the index.php page is the skin's main html. ```--WIP "default" theme```

Modify the HTML by adding ```{skin_url}``` infront of any places where css/js and images are loaded for your theme. minus the beginning forward slash for instance if you had ```css/styles.css``` the new path would look like ```{skin_url}css/styles.css```

You can load the skin you want by using this command in your controller
```php
$this->skin->load_skin("skin_name");
```

where ```"skin_name"``` is the directory name in the ```application/views/themes``` path optionally you can also load a page by using 
```php
$this->skin->load_page("page_name");
```

where ```"page_name"``` is the file name in the ```application/views/themes/skin_name/pages``` path

to parse and display the skin simply use this command
```php
$this->skin->show($this);
```

```$this``` is simply a reference to the current controller and does not need to be modified