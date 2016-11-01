# Endpoints

All requests should at least return a HTTP status.

## User Endpoint

* **`GET`** `/api/user/{username}`
  * Returns the user object from the database.
  * [`UserObject`](https://github.com/garden-stream/garden/wiki/Types#userobject)

* **`GET`** `/api/user/{username}/followers`
  * Returns an array containing all users "following" the specified user.
  * [`[UserObject]`](https://github.com/garden-stream/garden/wiki/Types#userobject)

* **`GET`** `/api/user/{username}/following`
  * Returns an array containing all users "followed" by the specified user.
  * [`[UserObject]`](https://github.com/garden-stream/garden/wiki/Types#userobject)

* **`GET`** `/api/user/{username}/posts
  * Returns an array containing all posts by the specified user.
  * `[PostObject]`

* **`POST`** `/api/user/{username}/follow`
  * Toggles the current user's "following" status for the specified user. Returns following status.
  * `boolean`
