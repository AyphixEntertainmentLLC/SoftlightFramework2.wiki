The ```sl-hide``` attribute is easy to use and very powerful it removes an element entirely from the DOM before being sent to the client if the expression in the attribute is true. You can call a function on your controller simply by doing this in the expression
```html
<div sl-hide="$inst->function_name()"></div>
```

this will call ```function_name()``` on your controller and if ```function_name()``` ever returns ```true``` than the div element is completely removed from the DOM.