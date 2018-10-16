### Constructor

Takes a model and view and acts as the controller between them

#### Parameters
`model` The model instance

`view` The view instance

#### Methods

`new Controller( model: object, view: object );`

#### Example

`new app.Controller(this.model, this.view);`
***


### setView

Loads and initialises the view

#### Parameters
`locationHash` The name of the view location

#### Methods

`Controller.prototype.setView = function (locationHash: string) `

#### Example

`this.Controller.setView( 'active' );`
***


### showAll
An event to fire on load. Will get all items and display them in the todo list.

#### Example

`this.Controller.showAll();`
***


### showActive
Renders all active tasks

#### Example

`this.Controller.showActive();`
***


### showCompleted
Renders all completed tasks

#### Example

`this.Controller.showCompleted();`

***


### addItem
An event to fire whenever you want to add an item. Simply pass in the event object and it'll handle the DOM insertion and saving of the new item.

#### Parameters

`title` The title of the todo to be added.

#### Methods

`Controller.prototype.addItem = function (title: string)`

#### Example

`this.Controller.addItem( 'New todo' );`

***

### editItem

 Triggers the item editing mode.

#### Parameters

`id` The id of the item to be edited.

#### Methods

`Controller.prototype.editItem = function (id: number|string)`

#### Example

`this.Controller.editItem( 34 );`

***

### editItemSave
Finishes the item editing mode successfully.

#### Parameters

`id` The id of the item to get updated.

`title` The new title for the item being edited.

#### Methods

`Controller.prototype.editItemSave = function (id: number, title: string)`

#### Examples

`this.Controller.editItemSave( 34, 'Updated title' );`

***

### editItemCancel

Cancels the item editing mode.

#### Parameters

`id` The id of the item being edited.
#### Methods

`Controller.prototype.editItemCancel = function (id: number|string)`

#### Example

`this.Controller.editItemCancel( 34 );`