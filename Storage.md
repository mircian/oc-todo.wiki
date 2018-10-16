
## Storage

### Constructor
 Creates a new client side storage object and will create an empty collection if no collection already exists.

#### Parameters
`name` The name of our DB we want to use

`callback` Our fake DB uses callbacks because in real life you probably would be making AJAX calls

#### Methods

`new Store( name: string, callback: function );`

#### Example

`this.storage = new app.Store(name);`

***


### find
 Finds items based on a query given as a JS object

#### Parameters
`query` The query to match against (i.e. {foo: 'bar'})

`callback` The callback to fire when the query has completed running

#### Methods

`Store.prototype.find = function (query: object, callback: function )`

#### Examples
`this.storage.find({ id: 34 }, callback);`

***


### save
Will save the given data to the DB. If no item exists it will create a new item, otherwise it'll simply update an existing item's properties

#### Parameters
`updateData` The data to save back into the DB

`callback` The callback to fire after saving

`id` An optional param to enter an ID of an item to update

#### Methods 

`Store.prototype.save = function (updateData: object, callback: function, id: number) {`

#### Examples
`this.storage.save({title: "New title"}, callback, 34);`

***


### generate_id

Generates and returns a new, unique id to be used when inserting. It checks existing ids to prevent colliding ids.

#### Examples
`var new_id = storage.generate_id();`


***
### remove

 Will remove an item from the Store based on its ID

#### Parameters
`id` The ID of the item you want to remove

`callback` The callback to fire after saving


#### Methods 

`Store.prototype.remove = function (id: number, callback: function) {`

#### Examples
`this.storage.remove(34, callback);`


***
### drop
Will drop all storage and start fresh

#### Parameters
`callback` The callback to fire after dropping the data

#### Examples
`this.storage.drop(callback);`

