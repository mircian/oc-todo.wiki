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

***

### removeItem

By giving it an ID it'll find the DOM element matching that ID, remove it from the DOM and also remove it from storage.

#### Parameters

`id` The ID of the item to remove from the DOM and storage
#### Methods

`Controller.prototype.removeItem = function (id: number|string)`

#### Example

`this.Controller.removeItem( 34 );`

### removeCompletedItems
Will remove all completed items from the DOM and storage.

#### Example

`this.Controller.removeCompletedItems();`

***

### toggleComplete
Give it an ID of a model and a checkbox and it will update the item in storage based on the checkbox's state.

#### Parameters

`id` The ID of the element to complete or uncomplete

`completed` Whether to mark it as completed or not

`silent` (optional) Prevent re-filtering the todo items

#### Methods

`Controller.prototype.toggleComplete = function (id: number, completed: boolean, silent: boolean)`

#### Examples

`Controller.toggleComplete(34, true)`

***


### toggleAll
Will toggle ALL checkboxes' on/off state and completeness of models.

#### Parameters

`completed` Whether to mark it as completed or not

#### Methods

`Controller.prototype.toggleAll = function (completed: boolean)`

#### Examples

`Controller.toggleAll(true)`

***

