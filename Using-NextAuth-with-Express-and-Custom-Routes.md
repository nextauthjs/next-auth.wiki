# How do I use custom Express behaviour or add custom routes when using NextAuth?

The [nextjs-starter](https://github.com/iaincollins/nextjs-starter/blob/master/index.js) project does this if you are looking for a working example.

There are two ways to do this.

The simplest way to do it is just to not pass a port to NextAuth, in which case you can use the instance of Express it returns and then set the Next.js fallback routing behaviour and start Express listening after you have added your custom routes:

````javascript
'use strict'

const next = require('next')
const nextAuth = require('next-auth')
const nextAuthConfig = require('./next-auth.config')

const nextApp = next({
  dir: '.',
  dev: (process.env.NODE_ENV === 'development')
})

nextApp
.prepare()
.then(() => {
  return nextAuthConfig()
})
.then(nextAuthOptions => {
  // Don't pass a port to NextAuth!
  if (nextAuthOptions.port) delete nextAuthOptions.port

  return nextAuth(nextApp, nextAuthOptions)
})
.then(nextAuthApp => {

  // Get instance of Express from NextAuth instance
  const expressApp = nextAuthApp.expressApp

  // Configure additional routes here
  expressApp.use("/api/v1/users", () => {})

  // Default catch-all handler to allow Next.js to handle all other routes
  expressApp.all('*', (req, res) => {
    let nextRequestHandler = nextApp.getRequestHandler()
    return nextRequestHandler(req, res)
  })

  expressApp.listen(process.env.PORT, err => {
    if (err) throw err
    console.log('> Ready on http://localhost:' + process.env.PORT)
  })
})
.catch(err => {
  console.log('An error occurred, unable to start the server')
  console.log(err)
})
````

If you want to do stuff with Express **before** you call NextAuth, you can also pass an Express instance to it, which it will use if passed. You can re-use this instance after NextAuth has been added too.

As with the first method, you'll also need avoid passing a port to to NextAuth and add Next.js fallback routing and start Express listening on a port yourself.

````javascript
'use strict'

const next = require('next')
const nextAuth = require('next-auth')
const nextAuthConfig = require('./next-auth.config')

// You can define a your own Express instance here and do stuff before passing
// it to NextAuth if you want
const express = require('express')
const expressApp = express()

const nextApp = next({
  dir: '.',
  dev: (process.env.NODE_ENV === 'development')
})

nextApp
.prepare()
.then(() => {
  return nextAuthConfig()
})
.then(nextAuthOptions => {

  // Pass your own Express instance to NextAuth - and don't pass a port!
  if (nextAuthOptions.port) delete nextAuthOptions.port
  nextAuthOptions.expressApp = expressApp

  nextAuth(nextApp, nextAuthOptions)
  
  // Configure additional routes here
  expressApp.use("/api/v1/users", () => {})
  
  // Default catch-all handler to allow Next.js to handle all other routes
  expressApp.all('*', (req, res) => {
    let nextRequestHandler = nextApp.getRequestHandler()
    return nextRequestHandler(req, res)
  })

  expressApp.listen(process.env.PORT, err => {
    if (err) throw err
    console.log('> Ready on http://localhost:' + process.env.PORT)
  })
})
.catch(err => {
  console.log('An error occurred, unable to start the server')
  console.log(err)
})
````
