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
export router from './router';
export schema from './schema';
```

`gifts/schema.js` looks like this:

``` js
import { mongoose.Schema as Schema } from 'mongoose';
const schema = new Schema({
    name: String,
    owner: ObjectId,
    target: ObjectId,
    cost: Float,
    groups: [ObjectId]
});

// any methods we might want would go here - perhaps "visualize", etc.

export const Gift = mongoose.model("Gift", schema);
```

`gifts/router.js` looks like this:

``` js
import { access, create, update, delete } from './operations';
import express from 'express';

const router = express.Router();
router.get("/:giftId", access.authorize, access.execute);
router.post("/", create.authorize, create.execute);
router.put("/:giftId", update.authorize, update.execute);
router.delete("/:giftId", delete.authorize, delete.execute);

export router;
```

`gifts/operations/index.js` looks like this:

``` js
export access from './access';
export create from './create';
export update from './update';
export delete from './delete';
```

The `access.js`, `create.js`, `update.js`, and `delete.js` files look similar. Below is `access.js`:

``` js
import Gift from '../schema.js';
// import mongoose

const accessor = (req, res, next) => {
    // using Mongoose, make sure ID is accessible to user
    req.params.giftId;
    // if access, next
    if (hasAccess) {
        next();
    } else {
        res.send("401 // 403, depending");
        next(new Error("Insufficient privileges");
    }
}

const executor = (err, req, res, next) => {
    if (err) {
        next('router');
    } else {
        // we have access. Execute!
        // get object representation from Mongoose
        // send down the line
        const obj = mongoose.get;
        res.send(obj);
        next();
    }
}

const pkg = {'authorize': accessor, 'execute': executor};
export pkg as access;
```