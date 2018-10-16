## Intro

The Todo app allows you to create and maintain a list of todo items, mark them as complete and filter. The app is written in vanilla Javascript and has no dependencies except for todomvc-common ( https://github.com/tastejs/todomvc-common ).

## Quickstart

In the current version, you should be able to run the app simply by cloning the repository and running `index.html` in your browser.

The app is initialized by bringing together all the components

```
function Todo( name ) {
	this.storage = new app.Store( name );
	this.model = new app.Model( this.storage );
	this.template = new app.Template();
	this.view = new app.View( this.template );
	this.controller = new app.Controller( this.model, this.view );
}

var todo = new Todo( 'todos-vanillajs' );
```

## Getting started with tests

The app was developed using a TDD pattern, tests are written and maintained using [Jasmine](https://jasmine.github.io).

In order to begin testing you'll need to make a local copy of the repository and run `npm install` in the root folder.
This will install the resources needed for testing.

All current tests are written in /test/ControllerSpec.js
In order to run the tests you'll need to open /test/SpecRunner.html in your browser.

## API

[Storage](https://github.com/mircian/oc-todo/wiki/Storage)

[Model](https://github.com/mircian/oc-todo/wiki/Model)

[View](https://github.com/mircian/oc-todo/wiki/View)

[Controller](https://github.com/mircian/oc-todo/wiki/Controller)

