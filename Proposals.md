# Proposals for NextAuth 2.0

## Simpler Configuration

It's proposed to simplify the API for 2.0, so that instead of 3 configuration files all you would need would be this:

```javascript
const next = require('next')
const nextAuth = require('next-auth')

require('dotenv').load()

const nextApp = next({
  dir: '.',
  dev: (process.env.NODE_ENV === 'development')
})

nextApp
.prepare()
.then(() => {
  return nextAuth.load(nextApp, {
     serverUrl: process.env.SERVER_URL,
     port: process.env.PORT,
     functions: NextAuth.Functions(process.env.CONNECTION_STRING),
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
         provider: NextAuth.Facebook,
         id: process.env.FACEBOOK_ID,
         secret: process.env.FACEBOOK_SECRET
       },
       "Twitter": {
         provider: NextAuth.Twitter,
         id: process.env.TWITTER_ID,
         secret: process.env.TWITTER_SECRET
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

It would include built in support for at least Mongo DB and MySQL and use the connection string to detect database type.

It would still be possible to define your own functions to integrate with a another database.

Some of the functions might change to make this easier, so that instead of general purpose `update()` and `insert()` methods they might be named after actions such as `createUser()`, `linkProvider()`, `unlinkProvider()`, `generateSigninToken()`, etc.

## New Features

### NextAuth Pages

* Built in 'white labeled' pages for displaying a sign in dialog and linking/unlinking accounts.
* Built in 'white labeled' pages for callbacks, error handling and email token messages.

These could be the default but you could specify your own URLs if you wished:

````javascript
pages: {
  signin: "/signin",
  callback: "/callback",
  checkEmail: "/check-email",
  error: "/error"
}
````

## NextAuth Components

We could also expose the components used to make these pages (e.g. `<NextAuth.SignInButton/>`, `<NextAuth.SignOutButton/>`), to make it easier to add them to a site.

Going further, a basic page could also be exported as `NextAuth.Component` to automatically add session data to every page if used in place of `React.Component` when declaring a page. It would otherwise work exactly like a React page in Next.js.

**Example**

````javascript
import React from 'react'
import { NextAuth } from 'next-auth'
 
export default class extends NextAuth.Page {
  render() {
    if (this.props.session.user) {
      return(
        <React.Fragment>
          <p>You are logged in as {this.props.session.user.name || this.props.session.user.email}.</p>
          <NextAuth.SignOutButton/>
        </React.Fragment>
        )
    } else {
      return(
        <React.Fragment>
          <p>You are not logged in.</p>
          <NextAuth.SignInButtons/>
        </React.Fragment>
      )
    }
  }
}
````

These components would take options like `<NextAuth.SignInButtons className="btn btn-primary">` to allow them to be easily styled. They would be simple HTML elements with perhaps (optional) JavaScript behaviour bound to them.

### Built in Database support

* Bundled strategies for user databases - such as an in-memory DB, Mongo DB and MySQL - but you can still define your own.
* Bundled strategies for session databases, but you can still define your own session store.

If the database type in the connection string was unrecognised (e.g. not `mongodb://` or `mysql://`) then it could return an error, but if it is recognised it would load the appropriate config, connect (and check the table structure if an SQLDB) then return pre-configured strategy so it "just works" out of the box.

NextAuth would of course need to be updated to only start once the promise returned by NextAuth.Functions() and NextAuth.Sessions() had returned

* Provider configuration could be much simpler for common providers.

We'd only bundle support for a few simple commonly used strategies - such as Facebook, Twitter and Google, but you'd still be able to define your own for any oAuth provider - the same way they are already configured for NextAuth.

For consistency, the providers.js method should probably always return a promise too.

### Better NextAuth Email

* Built in email templates.

I'd like to include nice looking HTML email templates for sending emails and bundle nodemailer.

This behaviour should of course still be able to be overridden as it is now.

### Bundle NextAuthClient

I'd like to expose NextAuthClient directly in NextAuth (as NextAuth.Client) if this can be done simply and cleanly.

It would provide a simpler way to use NextAuth and ensure both could be updated easily and were always in sync.