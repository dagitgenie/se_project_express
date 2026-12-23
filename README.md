# WTWR Backend

An Express and MongoDB API for the [WTWR Frontend](https://github.com/dagitgenie/se_project_react). It stores users and clothing items and supports account authentication, profile updates, item creation, deletion and likes.

Deployment availability has not been verified. The instructions below describe local development, not a confirmed live service.

## Stack and architecture

Node.js, Express, MongoDB and Mongoose. `app.js` configures the server, database connection, middleware and router. `routes/` maps requests to `controllers/`; `models/` defines stored data. `middlewares/` handles authentication, validation, logging and errors; `errors/` and `utils/` provide supporting modules.

## Local setup

Install Node.js and npm, and run a local MongoDB server. The current `app.js` connects to `mongodb://localhost:27017/wtwr_db`; the MongoDB URI is not configurable through an environment variable in this version.

Clone this repository, then from its directory:

```sh
npm install
npm run dev
```

The server defaults to port 3001. `npm start` runs without nodemon. Run `npm run lint` for the configured ESLint check. No test script is defined in `package.json`; these commands have not been run as part of this documentation review.

## Configuration

| Variable | Purpose |
| --- | --- |
| `PORT` | Server port; defaults to `3001`. |
| `JWT_SECRET` | Signing and verification secret for JWTs. Set it in the process environment; keep it out of version control. |

The current configuration has a development fallback if `JWT_SECRET` is unset. Do not rely on that fallback for production. The reviewed app does not load an `.env` file automatically.

## API

Sign-up, sign-in and listing items are public. Sign-in returns a token; send it on the other routes as `Authorization: Bearer <token>`.

| Method | Path | Purpose | Authentication |
| --- | --- | --- | --- |
| POST | `/signup` | Create an account | No |
| POST | `/signin` | Sign in | No |
| GET | `/items` | List clothing items | No |
| GET | `/users/me` | Get the current user | Bearer token |
| PATCH | `/users/me` | Update the current profile | Bearer token |
| POST | `/items` | Create a clothing item | Bearer token |
| DELETE | `/items/:itemId` | Delete an owned item | Bearer token |
| PUT | `/items/:itemId/likes` | Like an item | Bearer token |
| DELETE | `/items/:itemId/likes` | Remove a like | Bearer token |

Request validation is implemented in `middlewares/validation.js`; models and controllers define the data and behavior. Review those files for current field requirements and responses.
