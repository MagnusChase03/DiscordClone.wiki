## API Functions

## Users

### Get User

Path: `/user`

Type: `GET`

Headers: token

```
var users = await conn.collection('users').find({ uuid: uuid }, {projection: {password: 0}}).limit(1).toArray();
```

Result:

```
{
    "Status": "Ok",
    "user": {
        "_id": "634b0d11943e78a4463ee09f",
        "uuid": 0,
        "username": "root",
        "servers": [
            0
        ]
    }
}
```

### Create User

Path: `/user`

Type: `POST`

Body: email, username, password

```
conn.collection('users').insertOne({ 
    uuid: lastUser[0].uuid + 1, 
    email: req.body.email,
    username: req.body.username, 
    password: req.body.password,
    servers: []
});
```

Result:

```
{
    "Status": "Ok"
}
```

### Delete User

Path: `/user/delete`

Type: `POST`

Body: uuid, password, token

```
for (var i = 0; i < users[0].servers.length; i++) {

    await conn.collection('servers').updateOne({ usid: users[0].servers[i] }, {
        $pull: {
            users: parseInt(uuid)
        }
    });

}

await conn.collection('users').deleteOne({ uuid: parseInt(uuid), password: password});
userTokens.getTokens().delete(token);

res.json({"Status": "Ok"});
```

Result:

```
{
    "Status": "Ok",
}
```

### Login

Path: `/user/login`

Type: `POST`

Body: username, password

```
var conn = db.getDB();
var users = await conn.collection('users').find({username: username, password: password}).limit(1).toArray();

if (users.length > 0) {

    var token = userTokens.generateToken();
    userTokens.getTokens().set(token, users[0].uuid);

    res.json({ "Status": "Ok", "token": token});

}
```

Result:

```
{
    "Status": "Ok",
    "token": "770c77cc8215d762a2"
}
```

### Logout

Path: `/user/logout`

Type: `POST`

Body: uuid, password

```
if (userTokens.getTokens().get(token) == parseInt(uuid)) {

    userTokens.getTokens().delete(token);
    res.json({"Status": "Ok"})

}
```

Result:

```
{
    "Status": "Ok"
}
```

## Server

### Get Server

Path: `/server`

Type: `GET`

Headers: uuid, token

```
var servers = [];
for (var i = 0; i < users[0].servers.length; i++) {

     var server = await conn.collection('servers').find({ usid: users[0].servers[i] },
         {projection: {messages: 0}}).limit(1).toArray();

     servers.push(server[0]);

}
res.json({"Status": "Ok", "servers": servers});
```

Result:

```
{
    "Status": "Ok",
    "servers": [
        {
            "_id": "634b0d11943e78a4463ee0a0",
            "usid": 0,
            "name": "rootServer",
            "owner": 0,
            "users": [
                0
            ]
        }
    ]
}
```

### Create Server

Path: `/server`

Type: `POST`

Body: uuid, token, name

```
conn.collection('servers').insertOne({
    usid: lastServer[0].usid + 1,
    name: req.body.name,
     owner: user,
     users: [user],
     messages: []
});
res.json({ "Stauts": "Ok" });
```

Result:

```
{
    "Stauts": "Ok"
}
```

### Delete Server

Path: `/server/delete`

Type: `POST`

Body: uuid, password, token, usid

```
for (var i = 0; i < servers[0].users.length; i++) {

    await conn.collection('user').updateOne({ uuid: servers[0].users[i] }, {
        $pull: {
            servers: parseInt(usid)
        }
    });
}

await conn.collection('servers').deleteOne({ usid: parseInt(usid)});

res.json({"Status": "Ok"});
```

Result:

```
{
    "Status": "Ok",
}
```

### Invite to server

Path: `/server/invite`

Type: `POST`

Body: uuid, token, usid

```
var conn = db.getDB();
var inviteServer = await conn.collection('servers').find({usid: parseInt(req.body.usid)}).limit(1).toArray();

if (inviteServer[0].owner == user) {

    var token = serverTokens.generateToken();
    serverTokens.getTokens().set(token, inviteServer[0].usid);

    res.json({ "Stauts": "Ok", "token": token});
}
```

Result:

```
{
    "Stauts": "Ok",
    "token": "345f8bb2368e3eb139"
}
```

### Join a server

Path: `/server/join`

Type: `POST`

Body: uuid, token, serverToken

```
var conn = db.getDB();

await conn.collection('servers').updateOne({ usid: serverUsid }, {$push: {users: user}});
await conn.collection('users').updateOne({ uuid: user }, { $push: { servers: serverUsid } });

serverTokens.getTokens().delete(req.body.serverToken);

res.json({"Status": "Ok"});
```

Result:

```
{
    "Status": "Ok"
}
```

### Get Messages

Path: `/server/message`

Type: `GET`

Headers: uuid, token, usid, num(amount you want), oldest(umid)

```
var messages = []
var start = servers[0].messages.length - 1;
var limit = 20;
if (req.headers.num != null) {

    limit = req.headers.num;

}

if (req.headers.oldest != null) {

    start = req.headers.oldest;

}

for (var i = start; i > start - limit && i >= 0; i--) {

    messages.push(servers[0].messages[i]);

}

res.json({ "Status": "Ok", "messages": messages });
```

Result:

```
{
    "Status": "Ok",
    "messages": [
        {
            "umid": 1,
            "date": 1665863403407,
            "user": 0,
            "content": "Hi there"
        },
        {
            "umid": 0,
            "user": 0,
            "date": 1665776198931,
            "content": "Hello World!"
        }
    ]
}
```

### Send Messages

Path: `/server/message`

Type: `POST`

Body: uuid, token, usid, content

```
var lastUmid = servers[0].messages[servers[0].messages.length - 1].umid;
var date = new Date().getTime();

await conn.collection('servers').updateOne({ usid: parseInt(req.body.usid) }, { $push: { messages: {

    umid: lastUmid + 1,
    date: date,
    user: user,
    content: req.body.content

}}});

res.json({"Status": "Ok"});
```

Result:

```
{
    "Status": "Ok"
}
```