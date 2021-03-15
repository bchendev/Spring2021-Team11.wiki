### Running Datastore Locally

By default, Datastore will try to connect to the database for your live site.
This is probably not what you want if you're testing your code locally. Instead,
you should run a local version of Datastore and tell your local code to connect
to that instead.

First, `cd` into the `todo-list` directory, and then start by running this
command:

```bash
gcloud beta emulators datastore start
```

In the output of that command, Find the line that looks like this:

```
Storage: /tmp/tmp.YOUR_PATH_HERE/emulators/datastore/WEB-INF/appengine-generated/local_db.bin
```

The `YOUR_PATH_HERE` part will be a random string of characters.

Copy the `/tmp/tmp.YOUR_PATH_HERE/emulators/datastore` path, not including the
`WEB-INF` part or anything after it.

In a **new console**, run this command, pasting in the path you copied from the
first console:

```bash
$(gcloud beta emulators datastore env-init --data-dir=/tmp/tmp.YOUR_PATH_HERE/emulators/datastore)
```

Then in that second console window, run your local server:

```bash
mvn package exec:java
```

**Note:** If you get a stack trace about authentication, you likely need to run
the above commands again!