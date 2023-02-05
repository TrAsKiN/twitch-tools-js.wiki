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

### `constructor(token, nickname)`

This method returns a new instance of the `Chat` object.

Parameters
* `token`: The authentication token of the user
* `nickname`: The user's nickname in the chat (must match the token)

### `connect(channel)`

This method connects the user to the channel and triggers events on the instance.

Parameters
* `channel`: The channel to join upon connection

## Events

The `Chat` object also triggers the following events:

### `'message'`

Triggered when a message is sent in the chat.

Properties
* `username`: The name of the user who sent the message.
* `content`: The message.
* `rawDate`: The raw parsed data.

### `'join'`

Triggered when a user joins the channel.

Properties
* `username`: The name of the user who joined.
* `rawDate`: The raw parsed data.

### `'left'`

Triggered when a user leaves the channel.

Properties
* `username`: The name of the user who left.
* `rawDate`: The raw parsed data.

## Usage

An example that listens to events:

```javascript
const chat = new Chat(token, nickname)

chat.on('message', ({ username, content }) => {
  console.log(`${username}: ${content}`)
})

chat.on('join', ({ username }) => {
  console.log(`${username} has joined the channel.`)
})

chat.on('left', ({ username }) => {
  console.log(`${username} has left the channel.`)
})

chat.connect(channel)
```