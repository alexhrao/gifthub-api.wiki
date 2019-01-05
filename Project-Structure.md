This document is an attempt to identify how the project will be structured.

## Design Principles

We want the design to be highly **modular**, **efficient**, and **as simple as possible**. Changing functionality should affect as few files as possible.

In essence, what we want is something like `microservices`. Though they won't actually be running on a separate server, the idea is that each module depends only on itself and the installed dependencies (i.e., `express`, MongoDB Driver, etc.).

## Base Directory

The base directory will have most (if not all) of our configuration files, such as `.babelrc`, `.eslintrc`, `.editorconfig`, etc. It will also have a folder called `src` for the source JS files, and `lib` for the compiled output.

## `src`

Our source directory is further split into _components_. Each component is a self-contained package that handles all the routing and control flow for that specific endpoint.

For example, the `groups` endpoint will have its own folder called `groups`, which would have the following:

* `index.js`
* `groups.routes.js`
* `groups.controller.js`

And more files as we see fit.

So, it could look something like this:

```
app.js

component1s:
    index.js
    component1s.router.js
    component1s.controller.js
component2s:
    index.js
    component2s.router.js
    component2s.controller.js
    helper.js
...
```
## Module Imports

For each component, importing the component _must_ produce the routing object (i.e., using `router.use(PATH, import.routes);`)

It is assumed that the routes imported will provide the functionality, ideally linking to the `controller.js` and other files as necessary.