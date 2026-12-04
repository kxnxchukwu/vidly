# Vidly

My first React project, built in 2019 while following an introductory React course. It is kept here as a record of where I started and is no longer maintained.

Vidly is a small video-rental front end:

- Movies table with sorting, pagination, genre filtering and search
- Like / delete with optimistic updates
- Login, registration and logout with JWT
- Protected routes and an add/edit movie form with validation
- Customers and rentals placeholder pages

## What I learned

- Building class components and passing state down through props
- Splitting UI into reusable pieces (table, pagination, form, inputs)
- Client-side routing with React Router
- Calling a REST API with axios, plus global error handling with interceptors
- Form validation with Joi
- Simple JWT-based authentication on the client

## Stack (as of 2019)

React 16, React Router 4, Create React App 3, axios, Bootstrap 4, Joi, react-toastify.
These versions are outdated; the code reflects how React was commonly written at the time.

## Running it

The app needs the course's companion Node.js API (`vidly-api`), which is not included in this repository. With that API running on `http://localhost:3900` (see `src/config.json`):

```bash
npm install
npm start
```
