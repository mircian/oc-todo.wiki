## Intro

The Todo app allows you to create and maintain a list of todo items, mark them as complete and filter.

## Getting started with tests

The app was developed using a TDD pattern, tests are written and maintained using [Jasmine](https://jasmine.github.io).

In order to begin testing you'll need to make a local copy of the repository and run `npm install` in the root folder.
This will install the resources needed for testing.

All current tests are written in /test/ControllerSpec.js
In order to run the tests you'll need to open /test/SpecRunner.html in your browser.

## App structure

The app uses a MVC pattern which is reflected in the JavaScript files in the JS folder.

There is only one screen which lists the todos. Above the list there is a field for adding new todos by pressing enter. Below the list there is a filter for the todos statuses.



[Performance audit](https://github.com/mircian/oc-todo/wiki/Performance-audit)