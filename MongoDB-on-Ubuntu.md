### SSH
If you want to perform installation on remote machine then first connect to this machine via SSH. Start the terminal and enter the following command:
```
ssh REMOTE_ADDRESS -l USER_NAME
```
You will then be asked to print USER_NAME's password.

To stop connection print ```exit```.

### Installing MongoDB Community Edition
Follow the instructions [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/#install-mongodb-community-edition).

### Creating user with admin privilege
Staart mongod process by running
```sudo service mongod start```

Then run the following commands:
```
mongo
use admin
db.createUser({
    user: "USER_NAME",
    pwd: "USER_PASSWORD",
    roles: ["userAdminAnyDatabase", "dbAdminAnyDatabase", "readWriteAnyDatabase"]
})
```

You can authenticate to any particular database by running
```
use DB_NAME
db.auth("USER_NAME", "USER_PASSWORD")
```

If the authentication is successful you'll see the following message:
```
1
```

Otherwise this one:
```
Error: Authentication failed.
0
```

### Configuring Mongo

Configuration file lives here: ```/etc/mongod.conf```


