View that abstracts away the browser's DOM completely. It has two simple entry points [bind](https://github.com/mircian/oc-todo/wiki/View#bind) & [render](https://github.com/mircian/oc-todo/wiki/View#render)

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

***


### render

Renders the given command with the options

#### Parameters

`viewCmd` The name of the view command to be rendered

`parameter` The options to be passed.

#### Methods

`View.prototype.render = function (viewCmd: string, parameter: object)`

#### Example

```
self.view.render('showEntries', { completed: true });
```

