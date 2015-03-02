
<img  width="200" align="right" src="https://i.cloudup.com/fDqKHg1ude.png" />

Deku is a library for creating UI components. It uses a virtual DOM to render components and updates the real DOM by diffing the virtual trees. It was heavily inspired by React but aims to be much leaner.

* It's small at roughly 8kb. 
* Supports npm, [duo](https://github.com/duojs/duo), and bower.
* It only supports IE10+ and better browsers.
* Server-side rendering.
* Handles all event delegation for you without virtual events.
* Batched and optimized updates using `requestAnimationFrame`.

## Get Started

* [[Installing]]
* [[Quick Start]]
* [[Using JSX]]
* [[Deku vs React]]

## Browser Support

[![Sauce Test Status](https://saucelabs.com/browser-matrix/deku.svg)](https://saucelabs.com/u/deku)

## Developing

Deku is built using [Browserify](https://github.com/substack/node-browserify) and Make. You can build the project by running `make` in the directory.

To run the tests you can call `make test` to run tests in Phantom or `make test-browser` to run the tests in a browser. See the Makefile for the rest of the tasks.

## Authors

* Anthony Short — anthony@segment.com
* Lance Pollard — lance@segment.com