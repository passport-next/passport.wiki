## Differences between Passport and Passport Next

[Passport Next](https://github.com/passport-next) was created as a fork of the
Passport repositories to keep authentication integrations current and
maintained.

Passport Next aims to:

- Keep integrations current with authentication providers
- Maintain up-to-date dependencies
- Address security issues promptly
- Support the Node.js versions declared by each package
- Distribute maintenance across an organization
- Follow [Semantic Versioning](https://semver.org/)
- Maintain an up-to-date changelog

Passport Next does not guarantee compatibility with upstream Passport packages.
Test your application and strategies thoroughly when migrating from upstream
Passport or between major Passport Next releases.

To join the maintenance team, open an issue in the relevant repository.

## Installation

Passport 4.x requires Node.js `^22.22.2 || >=24.15.0` and is distributed as
native ESM.

```shell
npm install @passport-next/passport
```

For an Express application using local authentication and sessions:

```shell
npm install express express-session @passport-next/passport-local
```

## Usage

### Imports

The default export is the shared Passport singleton. Constructors and strategy
base classes are also available as named exports.

```js
import express from 'express';
import expressSession from 'express-session';
import passport from '@passport-next/passport';
import { Strategy as LocalStrategy } from '@passport-next/passport-local';
```

### Strategies

Passport uses strategies to authenticate requests. Strategies can verify local
credentials or delegate authentication to OAuth, OpenID, and other identity
providers.

Configure each strategy before authenticating requests. The current local
strategy supports an async verification function that returns an object
containing `user` and optional `info` and `status` properties.

```js
passport.use(new LocalStrategy(async (username, password) => {
  const user = await User.findOne({ username });

  if (!user || !user.verifyPassword(password)) {
    return {
      user: false,
      info: { message: 'Incorrect username or password.' }
    };
  }

  return { user };
}));
```

Errors thrown by the async verification function are passed to Passport's error
handling.

Most strategies written for Passport Next 3.x should continue to work with 4.x.
Passport still accepts strategy objects that implement
`authenticate(request, options)` and augments them with `success`, `fail`,
`redirect`, `pass`, and `error`. A strategy does not need to pass an
`instanceof` check.

Custom strategy packages may still require updates for native ESM, supported
Node.js versions, or changes to their own dependencies.

### Sessions

Passport can maintain persistent login sessions. The application supplies
functions that serialize an authenticated user into the session and deserialize
that value on subsequent requests.

Passport 4.x invokes serializers and deserializers using a request-first
signature. They can return a synchronous result or a Promise.

```js
passport.serializeUser((_request, user) => user.id);

passport.deserializeUser(async (_request, id) => {
  const user = await User.findById(id);
  return user || false;
});
```

A serializer normally returns a small stable identifier. A deserializer returns
the corresponding user, or `false` if that user no longer exists.

Callback-style hooks remain supported:

```js
passport.serializeUser((_request, user, done) => {
  done(null, user.id);
});

passport.deserializeUser((_request, id, done) => {
  User.findById(id)
    .then(user => {
      done(null, user || false);
    })
    .catch(error => {
      done(error);
    });
});
```

Do not return `done(...)`. Passport treats non-`undefined` return values and
Promises as handler results.

### Middleware

Use `passport.initialize()` for every application using Passport. When
persistent sessions are enabled, configure `express-session` before Passport
and add `passport.session()`.

```js
const app = express();

app.use(express.static(new URL('../public', import.meta.url).pathname));
app.use(express.urlencoded({ extended: false }));

app.use(expressSession({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    sameSite: 'lax',
    secure: process.env.NODE_ENV === 'production'
  }
}));

app.use(passport.initialize());
app.use(passport.session());
```

`cookie-parser` is not required by `express-session`.

Use a strong secret supplied through application configuration rather than
hard-coding it. Production applications using secure cookies must also be
served over HTTPS and may need to configure Express's `trust proxy` setting.

### Authenticate Requests

Use `passport.authenticate()` as route middleware.

```js
app.post(
  '/login',
  passport.authenticate('local', {
    failureRedirect: '/login',
    successRedirect: '/'
  })
);
```

Passport supports both success and failure redirects without requiring Express's
`response.redirect()` method. It uses the framework method when available and
falls back to the native Node.js response API for Connect-compatible responses.

An application callback can take complete control over the result:

```js
app.post('/login', (request, response, next) => {
  passport.authenticate('local', async (error, user, info) => {
    try {
      if (error) {
        next(error);
        return;
      }

      if (!user) {
        response.status(401).json({
          authenticated: false,
          info
        });
        return;
      }

      await request.logIn(user);

      response.json({
        authenticated: true,
        user
      });
    } catch (loginError) {
      next(loginError);
    }
  })(request, response, next);
});
```

When supplying an authentication callback, the application is responsible for
logging in the user, establishing any session, and sending the response.

### Log In a User

Passport adds `logIn()` and its alias `login()` to initialized requests. The
method assigns the authenticated user and, unless sessions are disabled,
serializes the user into the session.

```js
app.post('/account/switch', async (request, response, next) => {
  try {
    const user = await User.findById(request.body.userId);
    await request.logIn(user);
    response.redirect('/account');
  } catch (error) {
    next(error);
  }
});
```

To authenticate only the current request without establishing a session:

```js
await request.logIn(user, { session: false });
```

### Protect Routes When Using Sessions

Passport adds `isAuthenticated()` and `isUnauthenticated()` to initialized
requests.

```js
const requireAuthentication = (request, response, next) => {
  if (request.isAuthenticated()) {
    next();
    return;
  }

  response.redirect('/login');
};

app.get('/account', requireAuthentication, (request, response) => {
  response.json(request.user);
});
```

For reusable session-protection middleware, see
[connect-ensure-login](https://github.com/jaredhanson/connect-ensure-login).

## Strategies

Passport supports strategies for local credentials, social authentication,
enterprise identity, API services, and other authentication protocols.

Common Passport Next strategies include:

| Strategy | Protocol |
| --- | --- |
| [Local](https://github.com/passport-next/passport-local) | Username and password |
| [OpenID](https://github.com/passport-next/passport-openid) | OpenID |
| [Facebook](https://github.com/passport-next/passport-facebook) | OAuth 2.0 |
| [Google](https://github.com/passport-next/passport-google-oauth2) | OAuth 2.0 |
| [Twitter](https://github.com/passport-next/passport-twitter) | OAuth |

Additional strategies can be found through the
[Passport strategy search](https://www.passportjs.org/packages/). Check package
compatibility, maintenance status, module format, and supported Node.js versions
before adding a strategy.

## Migration Notes

When migrating from Passport Next 3.x to 4.x:

- Use ESM `import` statements instead of CommonJS `require()`
- Run a supported Node.js version
- Update custom strategy imports for ESM where necessary
- Change serializers, deserializers, and auth-info transforms to the
  request-first signature
- Call `done(...)` without returning it when retaining callback-style hooks
- Review custom `userProperty` values because Passport rejects protected request
  properties such as `__proto__`, `_passport`, and `logIn`

See the repository
[CHANGELOG](https://github.com/passport-next/passport/blob/master/CHANGELOG.md)
for the complete list of changes.

## Examples and Help

- [Passport Next organization](https://github.com/passport-next)
- [Passport Next issues](https://github.com/passport-next/passport/issues)
- [Passport Local](https://github.com/passport-next/passport-local)
- [Express](https://expressjs.com/)
- [Node.js release schedule](https://github.com/nodejs/Release)
- Questions tagged `passport.js`
