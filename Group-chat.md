> This page is under construction.

## Protocol overview
Instead of relying on the server to manage groups, we decided to let clients do the job. Every administrative task is carried out by clients. Group chat in Kontalk is more of a self-controlled group of people.  
All messages are multicasted to the other participants through [XEP-0033](http://xmpp.org/extensions/xep-0033.html).

## Creating groups
A user that wants to initiate a group sends a create command to all participants by using a special message stanza, indicating a group ID and optionally a group name. Participants list is indicated in the address list by using XEP-0033.

```xml
<message from='david@beta.kontalk.net/home' to='beta.kontalk.net'>
  <addresses xmlns='http://jabber.org/protocol/address'>
    <address type='to' jid='alice@beta.kontalk.net'/>
    <address type='to' jid='bob@beta.kontalk.net'/>
  </addresses>
  <group xmlns='http://kontalk.org/extensions/message#group' id='GROUP-ID'/>
  <!-- a missing body marks a group creation command -->
</message>
```

## Sending messages
Any user that wants to send a message to the group can send a normal message stanza to all participants using XEP-0033 as usual. The group ID must be included in every message.

```xml
<message from='david@beta.kontalk.net/home' to='beta.kontalk.net'>
  <addresses xmlns='http://jabber.org/protocol/address'>
    <address type='to' jid='alice@beta.kontalk.net'/>
    <address type='to' jid='bob@beta.kontalk.net'/>
  </addresses>
  <group xmlns='http://kontalk.org/extensions/message#group' id='GROUP-ID'/>
  <body>Hello group!</body>
</message>
```

## Adding users to the group
(The group creator|Anyone) can add users by sending a group command:

```xml
<message from='david@beta.kontalk.net/home' to='beta.kontalk.net'>
  <addresses xmlns='http://jabber.org/protocol/address'>
    <address type='to' jid='alice@beta.kontalk.net'/>
    <address type='to' jid='bob@beta.kontalk.net'/>
    <!-- this is the new participant -->
    <address type='to' jid='charlie@beta.kontalk.net'/>
  </addresses>
  <group xmlns='http://kontalk.org/extensions/message#group' id='GROUP-ID'/>
  <!-- a missing body marks a group command -->
</message>
```

## Leaving the group
If a user wants to leave a group, he/she must send a part command:

```xml
<message from='david@beta.kontalk.net/home' to='beta.kontalk.net'>
  <addresses xmlns='http://jabber.org/protocol/address'>
    <address type='to' jid='alice@beta.kontalk.net'/>
    <address type='to' jid='bob@beta.kontalk.net'/>
    <address type='to' jid='charlie@beta.kontalk.net'/>
  </addresses>
  <group xmlns='http://kontalk.org/extensions/message#group' id='GROUP-ID'>
    <part/>
  </group>
  <!-- a missing body marks a group command -->
</message>
```

When the other users receive this command, they should not consider the sender to be part of the group anymore.

## Security concerns
Because this protocol is completely controlled by clients, a client must be implemented to correctly interpret and carry out protocol commands in a secure way, filtering unsolicited or unwanted stanzas if necessary. **TODO examples**

## Encryption
All group stanzas are encrypted using a multirecipient key as of OpenPGP specification. The only thing that must be kept in cleartext is the XEP-0033 address list, which must be read by the server so it can deliver the message to all users. However group ID and all other information can be encrypted.