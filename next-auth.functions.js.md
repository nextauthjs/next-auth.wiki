# next-auth.functions.js

The config file **next-auth.functions.js** returns a promise with the following methods, all of which return a promise.

* find({id,email,emailToken,provider})
* insert(user)
* update(user)
* remove(id)
* serialize(user)
* deserialize(id)
* sendSignInEmail({email, url})