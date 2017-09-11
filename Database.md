PixelBuilt-Quests works by using a database to store the triggers and the progress of players, trough and ONLY trough MongoDB, as it's the only currently supported database server. Follow [their tutorial](https://docs.mongodb.com/manual/installation/) if you don't know how to setup a MongoDB server.

You can fill your database settings in the config, where:
```
database {
  # Change the IP and port if you need
  URL="mongodb://127.0.0.1:27017"
  database="PixelQuests"
}
```

* `URL`: this is the URL of your MongoDB server. If using a local db server, let it as is, or change the port if you run it with a different one. If you run the db server externally, replace the `127.0.0.1` with your external IP.

* `database`: this is the name of the database that our data should be stored on.

Currently, only MongoDB is supported by the plugin, but support for other database servers (RethinkDB, Redis...) is planned.