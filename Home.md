This is a place to find documentation for NextAuth - and where future changes are proposed.

## Documentation

### Routes

* POST /auth/email/signin
* GET /auth/email/signin/:token
* POST /auth/signout
* GET /auth/csrf
* GET /auth/session
* GET /auth/linked
* GET /auth/oauth/${provider}
* GET /auth/oauth/${provider}/callback
* POST /auth/oauth/${provider}/unlink
* GET /auth/providers

### Pages

### Configuration

* .env
* next-auth.config.js
* [next-auth.functions.js](next-auth.functions.js)
  * find({id,email,emailToken,provider})
  * insert(user)
  * update(user)
  * remove(id)
  * serialize(user)
  * deserialize(id)
* next-auth.providers.js

# Proposals