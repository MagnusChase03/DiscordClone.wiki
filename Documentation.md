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

Body: uuid, token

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
