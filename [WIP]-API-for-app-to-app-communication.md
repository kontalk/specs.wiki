*Note: Relevant discussion in https://github.com/kontalk/androidclient/issues/744*

This page describes the desired API. It is still an early work in progress and will change through time.

# General notes
The request format will be reasonably RESTful. All communication is asynchronous. When the web client requests information, it may be returned at any time. The Android client is also allowed to send responses without the web client requesting it (if it wants to notify the web client of changes), the web client is expected to apply changes on receiving them.

The API will always return JSON, containing the command and result. If binary data has to be sent, it will be base-64 encoded.

The result may not contain all the desired fields. In case fields are missing, the web client is expected to only update the given fields in its own internal data.

# Functions
## Contact management
### contacts
Get a list of all contacts.

Example request:
```
GET contacts
```

Example response:
```
{
    "command": "contacts",
    "result": [{
        "id": "johndoe@beta.kontalk.net"
    }, {
        "id": "foobar@beta.kontalk.net"
    }]
}
```

### contact/*id*
Get all info of a single user

Example request:
```
contact/johndoe@beta.kontalk.net
```

Example response:
```
{
    "command": "contact",
    "result": {
        "id": "johndoe@beta.kontalk.net",
        "name": "John Doe",
        "status": "",
        "picture": <base64-encoded image>,
        "lastActivity": 0
    }
}
```

### contact/*id*/name
Get the name of a contact.

Example request:
```
contact/johndoe@beta.kontalk.net/name
```

Example response:
```
{
    "command": "contact",
    "result": {
        "id": "johndoe@beta.kontalk.net",
        "name": "John Doe"
    }
}
```

### contact/*id*/status
Get the status of a contact.

Example request:
```
contact/johndoe@beta.kontalk.net/status
```

Example response:
```
{
    "command": "contact",
    "result": {
        "id": "johndoe@beta.kontalk.net",
        "status": "The name is Doe. John, Doe."
    }
}
```

### contact/*id*/picture
Get the profile picture of a contact.

Example request:
```
contact/johndoe@beta.kontalk.net/picture
```

Example response:
```
{
    "command": "contact",
    "result": {
        "id": "johndoe@beta.kontalk.net",
        "picture": <base64-encoded image>
    }
}

### contact/*id*/lastActivity
Get the amount of minutes since last activity of a contact.

If lastActivity is 0, the contact is currently active.

Example request:
```
contact/johndoe@beta.kontalk.net/lastActivity
```

Example response:
```
{
    "command": "contact",
    "result": {
        "id": "johndoe@beta.kontalk.net",
        "lastActivity": 9
    }
}
```

## Conversation management
### conversations
Get a list of all conversations.

Example request:
```
GET conversations
```

Example response:
```
{
    "command": "conversations",
    "result": [{
        "id": "johndoe@beta.kontalk.net",
    }, {
        "id": "kittenloversanonymous",
    }]
}
```

### conversation/*id*
Get all info of a single conversation.

Example request:
```
conversation/kittenloversanonymous
```

Example response:
```
{
    "command": "conversation",
    "result": {
        "id": "kittenloversanonymous",
        "name": "Kitten Lovers Anonymous",
        "type": "group",
        "participants": [{
            "id": "johndoe@beta.kontalk.net",
            "role": "member"
        }, {
            "id": "foobar@beta.kontalk.net",
            "role": "admin"
        },
        "messages": [{
            "from": "foobar@beta.kontalk.net",
            "content": "Welcome to my group!",
            "timestamp": 1464386320
        }, {
            "from": "johndoe@beta.kontalk.net",
            "content": "Thanks!",
            "timestamp": 1464386340
        }]
    }
}
```