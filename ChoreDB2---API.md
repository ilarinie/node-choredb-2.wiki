# ChoreDB2 - API

ChoreDB2 - API is for commune management applications. It can keep track of usual chores, budget and purchases of a commune and optionally send notifications to a specified telegram channel.

## Installation

git clone git@github.com:ilarinie/node-choredb-2.git

cd node-choredb-2

yarn

If you want to run your own ChoreDB API, just run as you would any NodeJS back end. I'd suggest for example nginx and passenger. Just point passenger root to the /public directory and set the startup file as src/server/server.js

ChoreDB API was built using PostgreSQL database, but others (may) be used by editing knexfile.js. The default database names are choredb for development and choredb-test for testing. Production database url is set by the DATABASE_URL environment variable. Once you have the database set up, you need to run db migrations by running "knex migrate:latest" in the project root.

Environment variables:

DATABASE_URL: the URL of the production database.
CHOREDB_SECRET_KEY: key used to sign JWT tokens.
CHOREDB_TELEGRAM_BOT_TOKEN: If you want to enable Telegram functionality, you should create a telegram bot, and get that bots token.

## Authentication

ChoreDB API uses JWT authentication. After a successful login the server responds with a token that is required for every subsequent request. The token needs to be in the 'Authorization' header and the value should be "JWT "+token. Please not the white space between JWT and the token itself.

## Basic usage

1. Every new user needs to first register a user account.
2. After registering and logging in, the user can either ask an existing commune admin to add them to a commune or create a new commune.
3. The user that created the commune is automatically an admin. Admins can add and remove chores and users.
4. Normal users can complete chores and add purchases.

## Telegram

ChoreDB API can send notifications to a specified Telegram channel. To enable this, you need the following:

1. A telegram bot and a corresponding bot token
2. Set the environment variable CHOREDB_TELEGRAM_BOT_TOKEN
3. Communes need to have the column 'telegram_channel_id' set
4. Communes need to invite your bot to the channel

# Endpoints

## Request and responses
- All params refer to the JSON body of the request. Only JSON request are accepted and responses are always JSON.
- All request, except login and register require an 'Authorization' header with a JWT token.
- Response format is { message: <response message from the server (string)> contents: <Object or array of objects requested> }
- Error format is { message: <the error message> }
- Exception to this is login which responses with { token: <JWT token }

## /auth

### POST /register
#### Params
- username: string
- password: string

### POST /login
#### Params
- username: string
- password: string

### GET /validate_token

## /communes
### GET /
#### Response
- commune: object
### POST /
#### Params
- name: string (commune name)
### PUT /
#### Params
- name: string (commune name, optional)
- telegram_channel_id: string (optional)
### POST /add_user
#### Params
- username: string (username to add to the commune, requires admin)

## /purchases
### GET /
#### Response
- purchases: array ( array of the users' communes purchases)

### POST /
#### Params
- description: string
- amount: number (0 - 99999)

### DELETE /:id
(Only valid if from the purchases creator)
(Creates a new purchase that cancels the "deleted" one by multiplying the amount by -1, description has the original purchases description and creation time)

## /chores
### GET /
#### Response
- chores: array (array of the users' communes chores)

### POST /
#### Params
- name: string
- priority: number (e.g. how often the chore should be done (0-99999)
- points: number (Points awarded for the user for completing the chore. Not used currently)
(requires admin)

### POST /:id/do
(Adds a completion (task) to the chore)

### DELETE /:id
Deletes the chore and any associated tasks (requires admin)

## /users
### GET /
Returns a list of the requesters communes users. User objects also include users tasks and purchases

### GET /profile
Returns the current users' complete info

### PUT /
#### Params
- name: string (optional)
Updates the users display name