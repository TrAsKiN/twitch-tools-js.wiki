## Importing the `Api` Object

To start using the API, you'll need to import the `Api` object into your project:

```js
import { Api } from '@traskin/twitch-tools-js'
```

## API Methods

The `Api` object has two main methods:

* `constructor(clientId, token, dev = false)`
* `async call(endpoint, method = 'GET', body = null)`
* `generateAuthUrl(scopes)`

### The `constructor` Method

The `constructor` method is used to create a new instance of the `Api` object. It requires three parameters:

* `clientId`: This is the application ID, which you'll need to create.
* `token`: This is the user's authentication token.
* `dev`: This is the working environment.

### The `call` Method

The `call` method is used to make API calls. It has three parameters:

* `endpoint`: This is the endpoint you want to query.
* `method`: This is the method for the endpoint. Default is 'GET'.
* `body`: This is the content you want to provide for the endpoint.

### The `generateAuthUrl` Method

The `generateAuthUrl` method is used to get the link for the user to accept authentication. It requires one parameter:

* `scopes`: This is an array with values for the scopes necessary for the application.