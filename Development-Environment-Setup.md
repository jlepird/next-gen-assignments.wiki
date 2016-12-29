### Prerequisites
Before you begin, ensure that your computer has the following programs installed:

#### PHP >7.0 with PostgreSQL module. 
On Ubuntu/Debian, you can install this with `apt-get`:

```
$ sudo add-apt-repository ppa:ondrej/php
$ sudo apt-get update
$ sudo apt-get install -y php7.0 php7.0-pgsql 
```

OSX users can install these modules through [Homebrew](http://brew.sh/):

```
$ brew update && brew tap homebrew/php
$ brew install php70 --with-postgresql
```

#### PostgreSQL server
You'll also need to setup a PostgreSQL server on your development computer. Debian's `apt-get` can also take care of this:

```
$ sudo apt-get install postgresql
```

Or on OSX via Homebrew:

```
$ brew install postgres
```

### Starting the Servers
Start the PostgreSQL server. On Ubuntu, you can do:
``` 
$ sudo /etc/init.d/postgresql restart
```

And on OSX:
```
$ brew tap homebrew/services
$ brew services start postgresql
```