# Installation

## Clone the repo 

Enter into its directory and `npm init`

Create a `.env` file in the root with following variables (changed to actual you want to use)

```shell
DATABASE_URL=postgres://url
TEST_DB_URL=postgres://anotherurl
SECRET=very-secret-word-no-one
```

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
