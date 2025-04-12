This section explains the basic knowledge required for understanding `judgels-client` codebase.

> THIS PAGE IS INCOMPLETE AND MAY CONTAIN OUTDATED INFORMATION

- [Tech stack](#tech-stack)
- [Authentication](#authentication)
- [Application layers](#application-layers)

## Tech stack

- [Preact](https://preactjs.com) (using `preact/compat` for compatibility with React)
- [Redux](https://redux.js.org/)
- [Yarn](https://yarnpkg.com/)
- [Palantir Blueprint](https://blueprintjs.com/)
- [Prettier](https://prettier.io/)

## Authentication

- Access token of the currently logged-in user is stored in local storage using [redux-persist](https://github.com/rt2zz/redux-persist).
- When hitting backend endpoints, the token is passed as an `Authorization` header in the HTTP request.

## Application layers

- **API modules**: JavaScript representation of backend endpoints. Example: `user.js`
- **Actions**: Redux thunks that handle backend API calls. Example: `userActions.js`
