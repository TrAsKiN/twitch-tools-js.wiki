## Importing the `Chat` Object

To start handling chat events, you need to import the `Chat` object into your project:

```js
import { Chat } from '@traskin/twitch-tools-js'
```

## `Chat` Methods

Requires scopes:
* `'chat:edit'`
* `'chat:read'`

The `Chat` object has the following methods:

### `constructor(clientId, token)`

This method returns a new instance of the `Chat` object.

Parameters
* `clientId`: The application's client ID
* `token`: The user's authentication token

### `static getScopes()`

This method returns an array of the required scopes.

### `connect()`

This method connects the user to the channel and triggers events on the instance.

## Events

### `'welcome'`

Triggered when the channel has been joined.

Properties
* `rawData`: The raw parsed data.

### `'ping'`

Triggered when a ping is sent by the server (the pong message is already handled, you don't have to worry about it).

Properties
* `rawData`: The raw parsed data.

### `'message'`

Triggered when a message is sent in the chat.

Properties
* `username`: The name of the user who sent the message.
* `content`: The message.
* `rawData`: The raw parsed data.

### `'join'`

Triggered when a user joins the channel.

Properties
* `username`: The name of the user who joined.
* `rawData`: The raw parsed data.

### `'left'`

Triggered when a user leaves the channel.

Properties
* `username`: The name of the user who left.
* `rawData`: The raw parsed data.

### `'command'`

Triggered when a received order is not handled.

Properties
* `rawData`: The raw parsed data.

## Usage

An example that listens to events:

```javascript
const chat = new Chat(clientId, token)

chat.addEventListener('message', ({ username, content }) => {
  console.log(`${username}: ${content}`)
})

chat.addEventListener('join', ({ username }) => {
  console.log(`${username} has joined the channel.`)
})

chat.addEventListener('left', ({ username }) => {
  console.log(`${username} has left the channel.`)
})

chat.connect()
```