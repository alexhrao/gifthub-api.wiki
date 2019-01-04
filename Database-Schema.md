This document helps to identify what the database will look like.

## Software

Since this project is primarily a learning exercise, the newer the better - To that end, we'll be using the `MERN` stack:

`M`ongoDB

`E`xpress.JS

`R`eact.JS

`N`ode.JS

`MongoDB` is a NoSQL document-oriented system for storing data, and does not enforce relationships.

In following with convention, all table and field names will be in `snake_case`.

## Objects

The database will, to some extent, represent the "real-life" objects of the app. At this point in time, those objects are:

* Users
* Groups
* Gifts

The relationships between these different objects vary. Since this is SCHEMA-less, it requires a touch of adjustment from traditional RDBMS style.

* One to One: Not really a problem - just use an [embedded document](https://docs.mongodb.com/manual/tutorial/model-embedded-one-to-one-relationships-between-documents/).
* One to Many: A minor problem, but it depends on what's being related. It makes most sense, however, to keep a reference to the `One` in each of the `Many`, as shown [here](https://docs.mongodb.com/manual/tutorial/model-referenced-one-to-many-relationships-between-documents/).
* Many to Many: Essentially a doubling of One to Many, as specified [here](http://blog.markstarkman.com/blog/2011/09/15/mongodb-many-to-many-relationship-data-modeling/).

It can be assumed that everything has an `_id`.

### Users

A `user` has the following properties:

* `name`: The user's name, as defined by the user
* `email`: The user's email address
* `user_id`: The _unique_ UserID, as chosen by the user
* `birthday`: The user's birthday as an ISO compliant date (`yyyymmdd`)
* `groups`: A mutable array of what groups this member is a part of.
* `default_groups`: An array of `group` references. See [here](https://docs.mongodb.com/manual/tutorial/model-referenced-one-to-many-relationships-between-documents/) for why we are allowing a small, rarely-changing array.
* `picture`: A URL to this user's image.

### Groups

A `group` has the following properties:

* `name`: The name of the group; this isn't unique!
* `admin`: The user who controls this group
* `users`: A mutable array of what users belong to this group

### Gifts

A `gift` has the following properties:

* `name`: The name of this gift
* `owner`: The User who created this gift
* `target`: The User this gift is meant for. In most cases, `owner === target`, so `target` is only populated if different from `owner`. If the 
* `cost`: The cost of a single gift
* `quantity`: The number of gifts the user would like
* `type`: The type of gift, as an `enum`: Either `gift` or `card`. If it's a `card`, then the `quantity` becomes the `cost`.
* `size`: The size for this gift (i.e., "Medium", "34", etc.).
* `url`: The URL for this gift
* `description`: A longer string describing this gift
* `color`: The color of this gift, as a string
* `rating`: From 0-5, where 0 means unrated.
* `category`: An array of possible categories, which are a (sort of) `enum`.
* `picture`: The URL for the picture that represents this gift.
* `stores`: A string that represents what store(s) this can be found. It's not an array because that would impose undue burden on the user, without any clear benefit
* `num_received`: How many of this gift has been received.
* `shared`: A document with two properties:
  * `groups`: The Groups this has been shared with
  * `users`: The users this has been shared with
* `blocked`: Users that this should explicitly _never_ be shown to.
