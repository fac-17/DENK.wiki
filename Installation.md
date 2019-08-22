# Installation

## Clone the repo 

Enter into its directory and `npm init`

Create a `.env` file in the root with following variables (changed to actual you want to use)

```shell
DATABASE_URL=postgres://url
TEST_DB_URL=postgres://anotherurl
SECRET=very-secret-word-no-one
```

The databases url are actual local databases you have access (like your local ones), can be the same.

### Initalise the DB

```
npm run db_init
```

## Test

`npm test`

## Run 

`npm start`

In dev mode:

`npm run dev`
