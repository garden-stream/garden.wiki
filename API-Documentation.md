All requests should at least return a HTTP status.

# Authentication

* **`POST`** `/api/auth/signup`
  * Expects a `username` and `password` in the body
  * Validates against [`UserObject`](https://github.com/garden-stream/garden/wiki/Structures#userobject) collection, as no duplicates are allowed
  * Returns 
```
username: <String>
token: <String>
```

 **`POST`** `/api/auth/signup`
  * Expects a `username` and `password` in the body
  * Validates against [`UserObject`](https://github.com/garden-stream/garden/wiki/Structures#userobject) collection to login.
  * Returns 
```
username: <String>
token: <String>
```

---

# User Endpoint

* **`GET`** `/api/user/`
  * Returns an array of all user objects.
  * [`[UserObject]`](https://github.com/garden-stream/garden/wiki/Structures#userobject)

* **`GET`** `/api/user/{username}`
  * Returns a user object for the specified user.
  * [`UserObject`](https://github.com/garden-stream/garden/wiki/Structures#userobject)

* **`GET`** `/api/user/{username}/followers`
  * Returns an array containing all users "following" the specified user.
  * [`[UserObject]`](https://github.com/garden-stream/garden/wiki/Structures#userobject)

* **`GET`** `/api/user/{username}/following`
  * Returns an array containing all users "followed" by the specified user.
  * [`[UserObject]`](https://github.com/garden-stream/garden/wiki/Structures#userobject)

* **`GET`** `/api/user/{username}/posts`
  * Returns an array containing all posts by the specified user.
  * [`[PostObject]`](https://github.com/garden-stream/garden/wiki/Structures#postobject)

* **`POST`** `/api/user/{_id}/follow`
  * Requires auth. Adds the specified user to the current user's "following" list. Returns user object for followed user.
  * [`UserObject`](https://github.com/garden-stream/garden/wiki/Structures#userobject)

* **`PUT`** `/api/user/{_id}/unfollow`
  * Requires auth. Removes the specified user from the current user's "following" list. Returns user object for followed user.
  * [`UserObject`](https://github.com/garden-stream/garden/wiki/Structures#userobject)

# Posts Endpoint

* **`PUT`** `/api/post/{id}`
  * Requires auth. Requires body of [`PostObject`](https://github.com/garden-stream/garden/wiki/Structures#postobject). Updates specified post with given `content` and `contentType`. Returns user object for current user. (What?)
  * [`PostObject`](https://github.com/garden-stream/garden/wiki/Structures#postobject)

* **`POST`** `/api/post`
  * Requires auth. Requires body of [`PostObject`](https://github.com/garden-stream/garden/wiki/Structures#postobject). Creates a new post with given `content` and `contentType`. Returns post object of new post.
  * [`PostObject`](https://github.com/garden-stream/garden/wiki/Structures#postobject)

---

# Feed Endpoint

* **`GET`** `/api/feed`
  * Requires auth. Returns an array of posts for all users followed by the authenticated user.
  * [`[PostObject]`](https://github.com/garden-stream/garden/wiki/Structures#postobject)
