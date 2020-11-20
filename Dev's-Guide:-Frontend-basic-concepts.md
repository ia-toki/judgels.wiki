This section explains the basic knowledge required for understanding Judgels codebase on the frontend side.

- [Tech stack](#tech-stack)
- [Authentication](#authentication)
- [Application layers](#application-layers)

## Tech stack

- [React](https://reactjs.org/) with [create-react-app](https://create-react-app.dev)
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