## Importing the `EventSub` Object

To start handling Twitch events, you need to import the `EventSub` object into your project:

```js
import { EventSub } from '@traskin/twitch-tools-js'
```

## `EventSub` Methods

Requires scopes:
* `'moderator:read:followers'`
* `'bits:read'`
* `'channel:read:goals'`
* `'channel:read:redemptions'`
* `'channel:read:subscriptions'`

The `EventSub` object has the following methods:

### `constructor(clientId, token, dev = false)`

This method returns a new instance of the `EventSub` object.

Parameters
* `clientId`: The application's client ID (to be created)
* `token`: The user's authentication token
* `dev`: The working environment (default is `false`)

### `connect()`

This method connects the WebSocket and listens to the events related to the user and triggers events on the instance.

### `disconnect()`

This method disconnects the WebSocket.

### `reconnect()`

This method forces the disconnection and attempts to reconnect the WebSocket.

## Events

Each triggered event has a unique `detail` property containing the details specific to the event.

### `'follow'`

Triggered when a user has just followed the channel.

### `'sub'`

Triggered when a user has just subscribed to the channel for the first time.

### `'subgift'`

Triggered when a user has just offered subscriptions to the channel.

### `'resub'`

Triggered when a user has just celebrated their re-subscription to the channel.

### `'cheer'`

Triggered when a user has just sent bits to the channel.

### `'raid'`

Triggered when a user has just raided the channel.

### `'channelpoints'`

Triggered when a user has just acquired a channel point reward.

### `'goal.start'`

Triggered when a goal has just started on the channel.

### `'goal.update'`

Triggered when a goal has just been updated on the channel.

### `'goal.end'`

Triggered when a goal has just ended on the channel.

## Usage

An example that listens to events:

```javascript
const eventSub = new EventSub(clientId, token)

eventSub.addEventListener('follow', ({ detail }) => {
  console.log(`${detail.user_name} just followed!`)
})

eventSub.addEventListener('sub', ({ detail }) => {
  console.log(detail)
})

eventSub.addEventListener('subgift', ({ detail }) => {
  console.log(detail)
})

eventSub.addEventListener('resub', ({ detail }) => {
  console.log(detail)
})

eventSub.addEventListener('cheer', ({ detail }) => {
  console.log(detail)
})

eventSub.addEventListener('raid', ({ detail }) => {
  console.log(detail)
})

eventSub.addEventListener('channelpoints', ({ detail }) => {
  console.log(detail)
})

eventSub.addEventListener('goal.start', ({ detail }) => {
  console.log(detail)
})

eventSub.addEventListener('goal.update', ({ detail }) => {
  console.log(detail)
})

eventSub.addEventListener('goal.end', ({ detail }) => {
  console.log(detail)
})

eventSub.connect()
```