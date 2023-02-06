### index.html
```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Example</title>
    <script type="module" src="https://cdn.jsdelivr.net/npm/@traskin/twitch-tools-js@1.0/twitch-tools.js"></script>
    <script type="module" src="app.js"></script>
</head>
<body>
    <a>Connect</a>
    <pre></pre>
</body>
</html>
```

### app.js
```javascript
import { Api, Chat, EventSub } from 'https://cdn.jsdelivr.net/npm/@traskin/twitch-tools-js@1.0/twitch-tools.js'

const clientId = 'your-client-application-id'

if (!window.location.hash) {
    const scopes = [... new Set([
        ... Chat.getScopes(),
        ... EventSub.getScopes()
    ])]
    document.querySelector('a').href = Api.generateAuthUrl(clientId, scopes)
} else {
    document.querySelector('a').remove()
    const userToken = document.location.hash.match(/access_token=(\w+)/)[1]
    const api = new Api(clientId, userToken)
    const chat = new Chat(clientId, userToken)
    const eventSub = new EventSub(clientId, userToken)

    const user = (await api.call('/users')).data.shift()
    document.querySelector('pre').append(
        `Connected as a ${user.display_name}\n`
    )

    chat.addEventListener('join', ({ detail }) => {
        document.querySelector('pre').append(
            `${detail.username} has joined the channel!\n`
        )
    })
    chat.addEventListener('left', ({ detail }) => {
        document.querySelector('pre').append(
            `${detail.username} has left the channel!\n`
        )
    })
    chat.addEventListener('message', ({ detail }) => {
        document.querySelector('pre').append(
            `${detail.username}: ${detail.content}\n`
        )
    })
    chat.connect()

    eventSub.addEventListener('follow', ({ detail }) => {
        document.querySelector('pre').append(
            `${detail.user_name} just followed!\n`
        )
    })
    eventSub.connect()
}
```