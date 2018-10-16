View that abstracts away the browser's DOM completely. It has two simple entry points:

### bind

Takes a todo application event and registers the handler

#### Parameters

`eventName` The name of the event for which to attach the handler.

`handler` Function to be called on the event.

#### Methods

`View.prototype.bind = function (event: string, handler: function)`

#### Example

```
self.view.bind('newTodo', function (title) {
	self.addItem(title);
});
```