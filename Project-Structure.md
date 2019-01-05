This document is an attempt to identify how the project will be structured.

## Design Principles

We want the design to be highly **modular**, **efficient**, and **as simple as possible**. Changing functionality should affect as few files as possible.

In essence, what we want is something like `microservices`. Though they won't actually be running on a separate server, the idea is that each module depends only on itself and the installed dependencies (i.e., `express`, MongoDB Driver, etc.).

## Base Directory

The base directory will have most (if not all) of our configuration files, such as `.babelrc`, `.eslintrc`, `.editorconfig`, etc. It will also have a folder called `src` for the source JS files, and `lib` for the compiled output.

## `src`

Our source directory is further split into _components_. Each component is a self-contained package that handles all the routing and control flow for that specific endpoint. At a minimum, each component has its own directory.

The inner workings of each package is completely up to the package itself - in essence, each could be considered a separate `npm` package (though actual `npm` publishing is not necessary).

However, to enable importing, _every_ component _must_ have an `index.js` that exports at least the following:

* `router`
  * The `express` router to use for this path
* `schema`
  * The `mongoose` schema to use for this object

As time goes on, this list will expand to include other necessary exports

## Example Package

Though the inner workings of each package could be considered a "black box", provided is _one_ possible implementation.

This is our package structure:

```
src
  app.js
  gifts
    index.js
    schema.js
    router.js
    operations
      index.js
      access.js
      create.js
      delete.js
      update.js
```

Our `app.js` looks like this:

``` js
import { router as giftRouter } from './gifts';
import { schema as giftSchema } from './gifts';
import express from 'express';


const app = express();
const routes = app.Router();

routes.use("/gifts", giftRouter);

app.use("/", routes);

const port = 3000;
app.listen(port, () => console.log(`Example app listening on port ${port}!`));
```

`gifts/index.js` looks like this:

``` js
import router from './router';
import schema from './schema';

export {router, schema};
```

`gifts/router.js` looks like this:

``` js
import { access, create, update, delete } from './operations';
import express from 'express';

const router = express.Router();

// for getting, we must check!
router.get("/:giftId", checker, access);

// for posting, we always need authorization
router.post("/", checker, create);

router.put("/:giftId", checker, update);

router.delete("/:giftId", checker, delete);

export router;
```