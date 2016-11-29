the ```sl-repeat``` attribute is incredibly powerful it allows you to repeat elements over an array and display them on the page as stylized HTML output for example say if we had a to-do list we could easily display those like so:

PHP:
```php
class Main extends CI_Controller {
    public function index() {
        $this->todo_items = array(
            "Mow the Lawn",
            "Shop",
            "Make Dinner",
            "Feed the Dog"
        );

        $this->skin->load_skin("default");
        $this->skin->show($this);
    }
}
```

HTML:
```html
<html>
    <head>
        <title>My First Skin</title>
    </head>
    <body>
        <ul>
            <li sl-repeat="item in todo_items">{{item}}</li>
        </ul>
    </body>
</html>
```

Result:
```html
<html>
    <head>
        <title>My First Skin</title>
    </head>
    <body>
        <ul>
            <li>Mow the Lawn</li>
            <li>Shop</li>
            <li>Make Dinner</li>
            <li>Feed the Dog</li>
        </ul>
    </body>
</html>
```

Let's modify this a bit to show more than just the item name

PHP:
```php
class Main extends CI_Controller {
    public function index() {
        $this->todo_items = array(
            array(
                "name" => "Mow the Lawn",
                "time" => "10:00 am"
            )
            array(
                "name" => "Shop",
                "time" => "11:00 am"
            )
            array(
                "name" => "Make Dinner",
                "time" => "12:00 am"
            )
            array(
                "name" => "Feed the Dog",
                "time" => "1:00 pm"
            )
        );

        $this->skin->load_skin("default");
        $this->skin->show($this);
    }
}
```

HTML:
```html
<html>
    <head>
        <title>My First Skin</title>
    </head>
    <body>
        <ul>
            <li sl-repeat="item in todo_items">{{item.name}}, {{item.time}}</li>
        </ul>
    </body>
</html>
```

Result:
```html
<html>
    <head>
        <title>My First Skin</title>
    </head>
    <body>
        <ul>
            <li>Mow the Lawn, 10:00 am</li>
            <li>Shop, 11:00 am</li>
            <li>Shop, 12:00 am</li>
            <li>Feed the Dog, 1:00pm</li>
        </ul>
    </body>
</html>
```

This can also be used with the 
```php
$this->db->select("*")->from("table")->get()->result();
```
commands as well the same way 