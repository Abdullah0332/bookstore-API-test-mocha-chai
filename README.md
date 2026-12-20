# bookstore

A small REST API for books, built with Express and MongoDB and covered by Mocha and Chai tests.

The code comes from the tutorial "Test a Node RESTful API with Mocha and Chai". `package.json` names Sam as the author.

## API

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/` | Welcome message |
| GET | `/book` | List books |
| POST | `/book` | Add a book |
| GET | `/book/:id` | Get one book |
| PUT | `/book/:id` | Update a book |
| DELETE | `/book/:id` | Delete a book |

A book requires `title`, `author`, `year` and `pages`.

## Built with

- Express, Mongoose, config, morgan, body-parser, CORS
- Mocha, Chai and chai-http for the tests

## Project structure

- `server.js`: app setup and routes
- `app/models/book.js`: book schema
- `app/routes/book.js`: route handlers
- `config/`: database address for each environment
- `test/book.js`: API tests

## Getting started

A running MongoDB server is required. Its address is the `DBHost` setting in `config/default.json`, `config/dev.json` and `config/test.json`, which point to a local server.

```bash
npm install
npm start
```

`npm start` uses the Windows `SET` command. On macOS or Linux, run:

```bash
NODE_ENV=dev node server.js
```

The API listens on port 8080.

## Tests

```bash
npm test
```

The tests delete every book before each case. All config files point to the same database, so change `DBHost` in the one used for testing to keep other data. The test script does not set `NODE_ENV`; set it to `test` to load `config/test.json`.

## Status

Learning project from 2021. It uses older library versions.
