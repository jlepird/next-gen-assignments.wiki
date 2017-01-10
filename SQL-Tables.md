Data are stored in the website by a [Postgresql](https://www.postgresql.org/) SQL server. This section describes each of the tables in the database and their relationships to one another. 

### Accessing the Database
To access the database, you'll first need to `ssh` into the web server using the command
```
cf ssh af-talent-marketplace
```
Full documentation is available [here](https://cloud.gov/docs/apps/using-ssh/#cf-ssh). The documentation also provides details on how to configure the `cf` application (see [here](https://cloud.gov/docs/getting-started/setup/)). 

When `ssh`ed into the cloud.gov environment, you don't have access to the `psql` command by default. Thankfully, the [18F](cloud.gov) team has provided binaries that our setup script automatically downloads. 

The database is run as a "service" within [cloud.gov](cloud.gov), and can be accessed via the `$DATABASE_URL` environment variable. 

Assuming you haven't moved anything around, you should be able to access the data via:

```
$ ./app/bin/psql/bin/psql $DATABASE_URL
```

### Database Layout
The following shows a relational diagram of the SQL tables-- you may find it handy to reference this as you use the following documentation.

![Database Organization](https://github.com/jlepird/next-gen-assignments/blob/sql_rearrange/docs/db_layout.png)

#### 