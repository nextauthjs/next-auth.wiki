Documentation for NextAuth - and where existing functionality and future changes are outlined.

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

* pages/auth/index.js
* pages/auth/error.js
* pages/auth/check-email.js
* pages/auth/callback.js

### [Configuration](Configuration)

[Configuration](Configuration) can be split across the following files for easier maintenance:

* .env
* next-auth.config.js
* [next-auth.functions.js](functions)
  * find({id,email,emailToken,provider})
  * insert(user, oAuthProfile)
  * update(user, oAuthProfile)
  * remove(id)
  * serialize(user)
  * deserialize(id)
  * sendSigninEmail({email, url}) 
* next-auth.providers.js

### [Proposal for v2.0](Proposals)

### Examples

* [Bundled Example](https://github.com/iaincollins/next-auth/tree/master/example) (simple)
* [Nextjs Starter Project](https://nextjs-starter.now.sh) (more complex, live demo)