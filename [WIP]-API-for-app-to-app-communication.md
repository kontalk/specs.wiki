*Note: Relevant discussion in https://github.com/kontalk/androidclient/issues/744*

This page describes the desired API. It is still an early work in progress and will change through time.

# General notes
The request format will be reasonably RESTful. All communication is asynchronous. When the web client requests information, it may be returned at any time. The Android client is also allowed to send responses without the web client requesting it (if it wants to notify the web client of changes), the web client is expected to apply changes on receiving them.

The API will always return JSON, containing the command and result. If binary data has to be sent, it will be base-64 encoded.

The result may not contain all the desired fields. In case fields are missing, the web client is expected to only update the given fields in its own internal data.

# Functions
## Contact management
### contacts
Get a list of all contacts, containing their ID, name, status message and seconds since last activity.

A lastActivity value of 0 means the user is currently active.

The picture has to be requested in another request, as it is most likely too large.

Example request:
```
GET contacts
```

Example response:
```
{
    "command": "contacts",
    "result": [{
        "id": "johndoe@beta.kontalk.net",
        "name": "John Doe",
        "status": "",
        "lastActivity": 0
    }, {
        "id": "foobar@beta.kontalk.net",
        "name": "Foobar",
        "status": "Foobarring it up",
        "lastActivity": 15
    }]
}
```

### contact/*id*
Get the contact info for a single user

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
        "lastActivity": 0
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
    "command": "contactPicture",
    "result": {
        "id": "johndoe@beta.kontalk.net",
        "picture": <base64-encoded image>
    }
}