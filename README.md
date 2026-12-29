# The Dogs Page

Single-page app to browse, search and filter dog breeds, and to create your own. It combines data from [The Dog API](https://thedogapi.com) with breeds saved in a PostgreSQL database.

Individual project built in 2023 for the Henry full stack bootcamp.

## Features

- Search breeds by name
- Filter by temperament or show only the breeds you created
- Sort by name and weight
- Breed detail page
- Create, edit and delete your own breeds, with form validation

## Tech stack

- **Client:** React, Redux, React Router, Axios, plain CSS
- **API:** Node.js, Express, Sequelize, PostgreSQL

## API

| Method | Route | Description |
|---|---|---|
| GET | `/dogs` | All breeds (API + database) |
| GET | `/dogs/:idRaza` | Breed detail |
| GET | `/name?name=` | Search by name |
| GET | `/temperaments` | All temperaments |
| POST | `/dogs` | Create a breed |
| PUT | `/dogs` | Edit a breed |
| DELETE | `/dogs/:idRaza` | Delete a breed |

## Run it locally

You need Node.js and an empty PostgreSQL database.

1. Start the API with your connection string:

```bash
cd api
npm install
DB_URL=postgres://user:password@localhost/dogs PORT=3001 npm start
```

2. In `client/src/index.js`, set `axios.defaults.baseURL` to `http://localhost:3001`.
3. Start the client:

```bash
cd client
npm install
npm start
```

> The API recreates its tables every time it starts, so saved breeds are lost on restart.
