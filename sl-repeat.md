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
        $this->skin->load_page("standard");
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
            <li>Shop</li>
            <li>Feed the Dog</li>
        </ul>
    </body>
</html>
```