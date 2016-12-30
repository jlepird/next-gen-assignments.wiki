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

### Configuring the SQL Server
First, you'll have to start the server. On Ubuntu, you can do:
``` 
$ sudo /etc/init.d/postgresql restart
```

And on OSX:
```
$ brew tap homebrew/services
$ brew services start postgresql
```

Once you've started the server, you'll have to set up a database to hold our data. The following should do the trick:

```
$ sudo -u postgres createuser --superuser $USER
$ sudo -u postgres psql
$ sudo -u postgres createdb $USER
```

All of our scripts are expecting the environment variable `DATABASE_URL` to contain the database name, so we'll have to set that in our startup script (`~/.bashrc` on most Linux distributions and `~/.bash_profile` on OSX). The following command will append this to your startup script:

```
echo "export DATABASE_URL=$USER" >> ~/.bashrc
```
You'll have to restart your terminal for this change to take effect.

Finally, setup all the required tables and populate them with the initial data by running 

```
./bin/setupSQL.sh
```

after you've `cd`ed into your local repository.

### Starting the Server
Once you've completed the previous steps, `cd` into the repository and run the following to start your local server:

```
php -S 0.0.0.0:8000 &
```

You will be able to access the website by navigating to `0.0.0.0:8000` in any web browser.