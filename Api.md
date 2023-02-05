## Importing the `Api` Object

To start using the API, you'll need to import the `Api` object into your project:

```js
import { Api } from '@traskin/twitch-tools-js'
```

## `Api` Methods

The `Api` object has the following methods:

### `constructor(clientId, token, dev = false)`

This method returns a new instance of the `Api` object.

Parameters
* `clientId`: The application's client ID (to be created)
* `token`: The user's authentication token
* `dev`: The working environment (default is `false`)

### `async call(endpoint, method = 'GET', body = null)`

This method makes an API call to the specified endpoint using the provided method and body. It returns the parsed response or throws an error if there was a problem.

Parameters
* `endpoint`: The endpoint to query
* `method`: The method for the endpoint (default is `'GET'`)
* `body`: The content to provide for the endpoint (default is `null`)

### `generateAuthUrl(scopes)`

This method returns a URL for the user to accept the authentication (to retrieve the token).

Parameters
* `scopes`: An array of scopes required for the application

## Usage

A simple example of how you can use the API to make a GET request to the `/users` endpoint:

```js
const api = new Api(clientId, token)

const response = await api.call('/users')
console.log(response)
```

An example of how to generate the authentication URL:

```js
const scopes = ['chat:read', 'channel:read:subscriptions']
const authUrl = api.generateAuthUrl(scopes)
console.log(authUrl)
```