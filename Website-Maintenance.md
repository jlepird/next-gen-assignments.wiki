This page documents common database operations, such as user account creation, de-activation, and privilege updates. 

### User account creation.
To add a new user account, first `ssh` into the website, and [access the database](https://github.com/jlepird/next-gen-assignments/wiki/SQL-Tables#accessing-the-database). 

REMINDER: when `ssh`ed into the website's database, you have root privileges, meaning you could do all sorts of evil things, like drop the entire database. Be careful, and please double check your queries!

#### Airman's account
To add an Airman's account, you can simply add an entry to the user's table:

```sql
insert into users values ('foo@example.com', 'foo@example.com', md5('userssupersecretpassword'), false, true, 'SMITH, JOHN');
```

The first two columns are the username and email, respectively, which are generally the same. The passwords in the database are hashed using MD5 to ensure their privacy in case they change it. The following two booleans indicate if the user is a billet owner and an airman on the VML, respectively. 

#### Billet Owner's Account
Similarly, to add a billet owners:

```sql
insert into users values ('bar@example.com', 'bar@example.com', md5('userssupersecretpassword'), true, false, 'DOE, JOHN');
```

Note the difference between the create an Airman script! The boolean values are swapped to indicate the change in role. 

#### Hybrid Account (both Airman and Position Owner)
To set up a hybrid account, simply change your insertion query to reflect that they're both an Airman and a position owner:

```sql
insert into users values ('baz@example.com', 'baz@example.com', md5('userssupersecretpassword'), true, false, 'DOE, TIMMY');
```

You can then assign billets to TIMMY DOE as described below.

### Assigning Billets to Users
Once you've created the user, you can then assign them billets after you've [accessed the database](https://github.com/jlepird/next-gen-assignments/wiki/SQL-Tables#accessing-the-database):

```sql
insert into billetowners values ('abc', 'bar@example.com');
```

This query will assign the billet `abc` to user `bar@example.com`. Billets can have multiple owners, and owners can own multiple billets. Each linkage will appear as one entry in the `billetowners` table.

### Password Reset
In case a user forgets his/her password, you can reset it by first [accessing the database](https://github.com/jlepird/next-gen-assignments/wiki/SQL-Tables#accessing-the-database) and then running the following query:

```sql
select * from users where username = 'users.email@us.af.mil'; -- do this first to make sure you've got the right user. 
update users set password = md5('usersnewsecretpassword') where username = 'users.email@us.af.mil'; 
```