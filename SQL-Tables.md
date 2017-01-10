Data are stored in the website by a [Postgresql](https://www.postgresql.org/) SQL server. This section describes each of the tables in the database and their relationships to one another. 

### Accessing the Database
To access the database, you'll first need to `ssh` into the web server using the command
```shell
cf ssh af-talent-marketplace
```
Full documentation is available [here](https://cloud.gov/docs/apps/using-ssh/#cf-ssh). The documentation also provides details on how to configure the `cf` application (see [here](https://cloud.gov/docs/getting-started/setup/)). 

When `ssh`ed into the cloud.gov environment, you don't have access to the `psql` command by default. Thankfully, the [18F](cloud.gov) team has provided binaries that our setup script automatically downloads. 

The database is run as a "service" within [cloud.gov](cloud.gov), and can be accessed via the `$DATABASE_URL` environment variable. 

Assuming you haven't moved anything around, you should be able to access the data via:

```shell
$ ./app/bin/psql/bin/psql $DATABASE_URL
```

### Database Layout
The following shows a relational diagram of the SQL tables-- you may find it handy to reference this as you use the following documentation.

![Database Organization](https://github.com/jlepird/next-gen-assignments/blob/sql_rearrange/docs/db_layout.png)

### Table Descriptions
This section provides a brief overview of the function of each table.

#### users
This table contains basic information about each of the website's users. The only thing of note here is that the passwords are hashed using [md5](https://en.wikipedia.org/wiki/MD5). Thus, to change the user `foo`'s password to `bar`, you'd need to run the following SQL:
```SQL
update users set password=md5('bar') where username='foo';
```

#### billetOwners
This table associates billets that exist with their owners. 

#### billetData
This table stores all non-description related data on the billets. Data are stored in [long format](http://stanford.edu/~ejdemyr/r-tutorials/wide-and-long/), so thus we have three columns:

1. `posn`: The position number in question.
1. `tkey`: The name of the data stored in `val`. 
1. `val`: The value of metric `tkey`. 

For example, if billet `abc` has a required AFSC of `61A`, then that entry in this table would be:

1. `abc`
1. `afsc`
1. `61A`

#### billetDescs
This table contains the long descriptions of the billets. Because of the `varchar(5000)` used to store the descriptions, this table is separate from `billetData` to save storage space. 

#### allowableDegrees
This table contains the academic codes used by AFPC and their "human" equivalents. 

#### locations
[Depreciated]. This table contains locations and their associated lat/lons. 

#### airmanPrefs
This table contains what preferences Airmen had. For example, if Airman `timmy`'s second choice was billet `abc`, then the following entry would appear:

1. `timmy`
1. `abc`
1. 2

#### billetPrefs
This table is the complement of `airmanPrefs`. 

#### acqLevels
This table decodes the acquisition codes used by AFPC into human-readable words. 

#### coreCodes
This table decodes AFSCs into English.

#### favorites
This table lists positions that users have favorited. For example, if user `timmy` favorites billet `abc`, then the following entry will appear:

1. `timmy`
2. `abc`

When `timmy` un-favorites `abc`, this record will be dropped in the database. 

#### userActivity
This table records when each user logs into the website.