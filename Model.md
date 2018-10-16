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

***


### read
Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look that up as the ID of the model to find. Lastly, you can pass it an object to match against.

#### Parameters
`query` A query to match models against

`callback` The callback to fire after the model is found

#### Methods

`Model.prototype.read = function (query : string|number|object, callback: function)`

#### Example

```
self.model.read( 34, function (data) {
	alert( data[0].title ); // The title from the db.
} );
```

***



### update
Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete.

#### Parameters
`id` The id of the model to update

`data` The properties to update and their new value

`callback` The callback to fire when the update is complete.

#### Methods

`Model.prototype.update = function (id: number, data: object, callback: function)`

#### Example

```
self.model.update(id, {title: title}, function () {
	self.view.render('editItemDone', {id: id, title: title});
});
```

***

### remove
Removes a model from storage

#### Parameters
`id` The ID of the model to remove

`callback` The callback to fire when the removal is complete.

#### Methods

`Model.prototype.remove = function (id: number, callback: function)`

#### Example

```
self.model.remove( 34, function () {
	// Remove item from DOM.
});
```

***

### removeAll
Will remove ALL data from storage.

#### Parameters
`callback` The callback to fire when the storage is wiped.

#### Methods

`Model.prototype.removeAll = function (callback: function)`

#### Example

```
self.model.removeAll( function() {
    alert( 'Storage wiped!' );
});
```

***