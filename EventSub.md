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

### `constructor(clientId, token)`

This method returns a new instance of the `EventSub` object.

Parameters
* `clientId`: The application's client ID (to be created)
* `token`: The user's authentication token

### `static getScopes()`

This method returns an array of the required scopes.

### `connect()`

This method connects the WebSocket and listens to the events related to the user and triggers events on the instance.

## Events

Each triggered event has a unique `detail` property containing the details specific to the event. See the [official documentation](https://dev.twitch.tv/docs/eventsub/eventsub-reference/#events) for more details on the content of the events.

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

### `'message'`

Triggered when a received message has not been handled.

Properties
* `detail`: The raw parsed data.

## Usage

An example that listens to events:

```javascript
const eventSub = new EventSub(clientId, token)

eventSub.addEventListener('follow', ({ detail }) => {
  console.log(`${detail.user_name} just followed!`)
})

eventSub.connect()
```