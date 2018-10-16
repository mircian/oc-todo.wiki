### Constructor
Creates a new Model instance and hooks up the [storage](https://github.com/mircian/oc-todo/wiki/Storage).

#### Parameters
`storage` A reference to the client side storage class

#### Methods

`new Model( storage: object );`

#### Example

`new app.Model(this.storage);`

***

### create
Creates a new todo model

#### Parameters
`title` The title of the task

`callback` The callback to fire after the model is created

#### Methods

`Model.prototype.create = function (title: string, callback: function)`

#### Example

```
self.model.create( title, function () {
	self.view.render( 'clearNewTodo' );
	self._filter( true );
} );
```