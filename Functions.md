# next-auth.functions.js

To be able to look up, create and update accounts NextAuth needs to know how to do those actions.

You define how these are defined by customising the **next-auth.functions.js** file.

The config file **next-auth.functions.js** returns a promise with the following methods, all of which return a promise:

* find({id,email,emailToken,provider})
* insert(user)
* update(user)
* remove(id)
* serialize(user)
* deserialize(id)
* sendSignInEmail({email, url})

# User

A fully populated user object looks something like this:

````json
{
  "_id":"5a6d87fe0bdf7621952b6877",
  "name": "Iain Collins",
  "email": "me@iaincollins.com",
  "emailToken": "a916c8fc-a77f-46d4-a43b-a600f265c5a1",
  "emailVerified": true,
  "twitter": {
    "id": "123456",
    "accessToken": "123ABC",
    "refreshToken": "123ABC"
  },
  "google": {
    "id": "123456",
    "accessToken": "123ABC",
    "refreshToken": "123ABC"
  },
  "facebook": {
    "id": "123456",
    "accessToken": "123ABC",
    "refreshToken": "123ABC"
  }
}
````

The User ID and Email Address Fields are assumed to be unique (you don't need to enforce this, but they will be treated as such).

The `{provider}.id` fields will also be treated as unique - that is, a single oAuth account will only be allowed to be linked against a single user account (but a single user account can be linked to multiple oAuth accounts if each are with different providers).

It doesn't care what your User ID field is called (e.g. `_id` or `id`) - you define how User ID's are returned in `serialize()`. You need to return this ID to the client via the `deserialize()` method, which how it it is exported.

Only users who are signed in will have access to the response from `deserialize()` - and only for their own account. If you wish to keep your internal IDs completely private you could create a property like `externalId` and use that in place of `_id` in all methods.

# Methods

## find({ id,email,emailToken,provider })

The **find()** methods should be able to return a user object by "User ID", "Email Address", "Email Token" or "Provider Name and Provider User ID". All arguments are strings, except provider which is an object that looks something like `{ name: "twitter", id: "123456" }`.

The Provider Name is taken from the Providers config and is always passed in lower case. The Provider ID is the ID of the user on that service (e.g. their internal Twitter or Facebook ID, which is not the same as their username).

* If a user is found, it should return a user object with an instance of `Promise.resolve(user)`
* If no user is found it should return an instance of `Promise.resolve(null)`, returning null as the value.
* If an error occurs (such as database connectivity error) it should return an instance of `Promise.reject()`.

### Example 

The example below is for Mongo DB.

````javascript
find: ({id, email, emailToken, provider} = {}) => {
  let query = {}

  // Find needs to support looking up a user by ID, Email, Email Token,
  // and Provider Name + Users ID for that Provider
  if (id) {
    query = { _id: MongoObjectId(id) }
  } else if (email) {
    query = { email: email }
  } else if (emailToken) {
    query = { emailToken: emailToken }
  } else if (provider) {
    query = { [`${provider.name}.id`]: provider.id }                
  }

  return new Promise((resolve, reject) => {
    usersCollection.findOne(query, (err, user) => {
      if (err) return reject(err)
      return resolve(user)
    })
  })
}
````

## insert(user)

**insert(user)** is called when creating a new user.

It is called when creating a user account when a sign in link is request for a new user:

````javascript
insert({
  email: "j.smith@example.com",
  emailToken: "123-456-ABC-DEF"
})
````

It is also called when creating a new user who is signing in via oAuth:

````javascript
insert({
  name: "J Smith",
  email: "j.smith@example.com",
  twitter: {
    id: "123456",
    accessToken: "123ABC",
    refreshToken: "123ABC"
  }
})
````

It should return an instance of `Promise.resolve(user)` with a user object, that includes an ID value on it that can be read internally by the `serialize()` method.

### Example

The example below is for Mongo DB.

````javascript
insert: (user) => {
  return new Promise((resolve, reject) => {
    usersCollection.insert(user, (err, response) => {
      if (err) return reject(err)

      // Mongo Client automatically adds an id to an inserted object, but 
      // if using a work-a-like we may need to add it from the response.
      if (!user._id && response._id) user._id = response._id

      return resolve(user)
    })
  })
}
````

## update(user)

### Example 

The example below is for Mongo DB.

````javascript
update: (user) => {
  return new Promise((resolve, reject) => {
    usersCollection.update({_id: MongoObjectId(user._id)}, user, {}, (err) => {
      if (err) return reject(err)
      return resolve(user)
    })
  })
}
````

## remove(id)

### Example 

The example below is for Mongo DB.

````javascript
remove: (id) => {
  return new Promise((resolve, reject) => {
    usersCollection.remove({_id: MongoObjectId(id)}, (err) => {
      if (err) return reject(err)
      return resolve(true)
    })
  })
}
````

## serialize(user)

Seralize turns the value of the ID key from a User object

### Example 

The example below is for Mongo DB.

````javascript
serialize: (user) => {
  // Supports serialization from Mongo Object *and* deserialize() object
  if (user.id) {
    return Promise.resolve(user.id) 
  } else if (user._id) {
    return Promise.resolve(user._id) 
  } else {
    return Promise.reject(new Error("Unable to serialise user"))
  }
}
````

## deserialize(id)

Deseralize turns a User ID into a normalized User object that is exported to clients.

It should not return private/sensitive fields.

### Example 

The example below is for Mongo DB.

````javascript
deserialize: (id) => {
  return new Promise((resolve, reject) => {
    usersCollection.findOne({ _id: MongoObjectId(id) }, (err, user) => {
      if (err) return reject(err)
        
      // If user not found (e.g. account deleted) return null object
      if (!user) return resolve(null)
        
      return resolve({
        id: user._id,
        name: user.name,
        email: user.email,
        emailVerified: user.emailVerified,
        admin: user.admin || false
      })
    })
  })
}
````

## sendSignInEmail({ email, url })

Defines the method for sending links for signing in over email.

You can use any method you want for this, but **nodemailer** is a popular method for sending email.

### Example
````javascript

const nodemailer = require('nodemailer')
const nodemailerSmtpTransport = require('nodemailer-smtp-transport')

…

sendSignInEmail: ({
  email = null,
  url = null
  } = {}) => {
  nodemailer
  .createTransport(nodemailerSmtpTransport({
    host: process.env.EMAIL_SERVER,
    port: process.env.EMAIL_PORT || 25,
    secure: true,
    auth: {
      user: process.env.EMAIL_USERNAME,
      pass: process.env.EMAIL_PASSWORD
    }
  }))
  .sendMail({
    to: email,
    from: process.env.EMAIL_FROM,
    subject: 'Sign in link',
    text: `Use the link below to sign in:\n\n${url}\n\n`,
    html: `<p>Use the link below to sign in:</p><p>${url}</p>`
  }, (err) => {
    if (err) {
      console.error('Error sending email to ' + email, err)
    }
  })
  if (process.env.NODE_ENV === 'development')  {
    console.log('Generated sign in link ' + url + ' for ' + email)
  }   
}
````