## Current configuration 

To use NextAuth you currently need to add an `index.js` file with something like this:

```javascript
const next = require('next')
const nextAuth = require('next-auth')
const nextAuthConfig = require('./next-auth.config')

// Load environment variables from .env
require('dotenv').load()

// Initialize Next.js
const nextApp = next({
  dir: '.',
  dev: (process.env.NODE_ENV === 'development')
})

// Add next-auth to next app
nextApp
.prepare()
.then(() => {
  // Load configuration and return config object
  return nextAuthConfig()
})
.then(nextAuthOptions => {
  // Pass Next.js App instance and NextAuth options to NextAuth
  return nextAuth(nextApp, nextAuthOptions)  
})
.then((response) => {
  console.log(`Ready on http://localhost:${process.env.PORT || 3000}`)
})
.catch(err => {
  console.log('An error occurred, unable to start the server')
  console.log(err)
})
````

Then copy config pages pages to your project:

* next-auth.config.js
* next-auth.functions.js
* next-auth.providers.js

Then you need to copy over auth pages:

* pages/auth/index.js
* pages/auth/error.js
* pages/check-email.js
* pages/callback.js

Lastly, you then configure it with a `.env` file:

````
SERVER_URL=http://localhost:3000
MONGO_URI=mongodb://localhost:27017/my-database
FACEBOOK_ID=
FACEBOOK_SECRET=
GOOGLE_ID=
GOOGLE_SECRET=
TWITTER_KEY=
TWITTER_SECRET=
EMAIL_FROM=username@gmail.com
EMAIL_SERVER=smtp.gmail.com
EMAIL_PORT=465
EMAIL_USERNAME=username@gmail.com
EMAIL_PASSWORD=
````

## Proposed configuration

I'd like to simplify this further, so all you need is an `index.js` file looks something like this:

```javascript
const next = require('next')
const nextAuth = require('next-auth')

require('dotenv').load()

nextApp
.prepare()
.then(() => {
  return nextAuth(nextApp,{
     port: process.env.PORT,
     users: NextAuth.Users(process.env.CONNECTION_STRING),
     sessions: NextAuth.Sessions(process.env.CONNECTION_STRING),
     email: {
       from: process.env.EMAIL_FROM,
       host: process.env.EMAIL_SERVER,
       port: process.env.EMAIL_PORT,
       username: process.env.EMAIL_USERNAME,
       password: process.env.EMAIL_PASSWORD
     },
     providers: {
       "Facebook": {
         id: process.env.FACEBOOK_ID,
         secret: process.env.FACEBOOK_SECRET,
         strategy: require('passport-facebook').Strategy
       },
       "Twitter": {
         id: process.env.TWITTER_ID,
         secret: process.env.TWITTER_SECRET,
         strategy: require('passport-twitter').Strategy
       }
     }
   })
})
.then((response) => {
  console.log(`Ready on http://localhost:${response.port}`)
})
.catch(err => {
  console.log('An error occurred, unable to start the server')
  console.log(err)
})
````

Features:

* Build in, 'white labeled' pages for displaying a sign in dialog and linking/unlinking accounts.
* Built in, 'white labeled' pages for callbacks, error handling and email token messages.

These could be the default and you could disable them all with a boolean attribute.

* Bundled strategies for user databases - such as Mongo DB and MySQL, but you can still define your own.
* Bundled strategies for session databases, but you can still define your own session store.

If the database type in the connection string was unrecognised (e.g. not `mongodb://` or `mysql://`) then it could return an error, but if it is recognised it would load the appropriate config, connect (and check the table structure if an SQLDB) then return pre-configured strategy so it "just works" out of the box.

NextAuth would of course need to be updated to only start once the promise returned by NextAuth.Users() and NextAuth.Sessions() had returned.

