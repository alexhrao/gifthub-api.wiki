This document helps to identify what the database will look like.

## Software

Since this project is primarily a learning exercise, the newer the better - To that end, we'll be using the `MERN` stack:

`M`ongoDB
`E`xpress.JS
`R`eact.JS
`N`ode.JS

`MongoDB` is a NoSQL document-oriented system for storing data, and does not enforce relationships.

In following with convention, all table and field names will be in `snake_case`.

## Base Objects

The database will, to some extent, represent the "real-life" objects of the app. At this point in time, those objects are:

* Users
* Groups
* Gifts

### Users

A single `user` has the following properties:

* `name`: The user's name, as defined by the user
* `email`: The user's email address
* `birthday`: The user's birthday as an ISO compliant date (`yyyymmdd`)
* `default_groups`: An array of `group` references. See [here](https://docs.mongodb.com/manual/tutorial/model-referenced-one-to-many-relationships-between-documents/) for why we are allowing a small, rarely-changing array.

### Groups

A single `group