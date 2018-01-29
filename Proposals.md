
## Proposed Simpler Configuration

I'd like to simplify usage so all you need is an `index.js` file looks something like this:

```javascript
const next = require('next')
const nextAuth = require('next-auth')

require('dotenv').load()

nextApp
.prepare()
.then(() => {
  return nextAuth(nextApp,{
     serverUrl: process.env.SERVER_URL,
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

## Proposed New Features

* Built in, 'white labeled' pages for displaying a sign in dialog and linking/unlinking accounts.
* Built in, 'white labeled' pages for callbacks, error handling and email token messages.

These could be the default but you could specify your own URLs:

````javascript
pages: {
  signin: "/signin",
  callback: "/callback",
  checkEmail: "/check-email",
  error: "/error"
}
````

We could also expose the components used to make these pages (e.g. `<NextAuth.SignInButton/>`, `<NextAuth.SignOutButton/>`), to make it easier to add them to a site.

Going further, a basic page could also be exported as `NextAuth.Component` to automatically add session data to every page if in place of `React.Component` when declaring a page. It would otherwise work exactly like a React page in Next.js.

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
          <NextAuth.SignInButton/>
        </React.Fragment>
      )
    }
  }
}
````

These components would take options like `<NextAUth.SignInButton className="btn btn-primary">` to allow them to be easily styled. They would be simple HTML elements with perhaps (optional) JavaScript behaviour bound to them.

Note: These elements would perhaps be better bundled with NextAuthClient, to make separation of client and server payloads easier?

* Bundled strategies for user databases - such as an in-memory DB, Mongo DB and MySQL - but you can still define your own.
* Bundled strategies for session databases, but you can still define your own session store.

If the database type in the connection string was unrecognised (e.g. not `mongodb://` or `mysql://`) then it could return an error, but if it is recognised it would load the appropriate config, connect (and check the table structure if an SQLDB) then return pre-configured strategy so it "just works" out of the box.

NextAuth would of course need to be updated to only start once the promise returned by NextAuth.Users() and NextAuth.Sessions() had returned. That's a small bit of refactoring.

* Provider configuration could be much simpler for common providers.

We'd only bundle support for a few simple commonly used strategies - such as Facebook, Twitter and Google, but you'd still be able to define your own for any oAuth provider - the same way they are already configured for NextAuth.

For consistency, the providers.js method should probably always return a promise too.

* Built in email templates.

I'd like to include nice looking HTML email templates for sending emails and bundle nodemailer.

This behaviour should of course still be able to be overridden as it is now.