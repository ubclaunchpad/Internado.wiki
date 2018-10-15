# Connecting to our Database

I ([Cowan](https://github.com/cowmanjoe)) have recently just set up the PostgreSQL database instance using Azure with my free account. I've created a table called job that contains the columns specified in the [schema proposal wiki page](https://github.com/ubclaunchpad/Internado/wiki/Proposed-Database-Schema). I've also entered some fake data that we can use for testing. 

I'll outline how you can access the database using [pgAdmin](https://www.pgadmin.org/), to perform queries on the data or make any changes you wish. Part of the steps below involves messaging me for the password (since it's may not be good to post on a public wiki) and adding you to the whitelist of the server. I wanted to err on the side of caution, but I think it's probably fine to put the password up here since I have to whitelist any machines that use the database and this very likely won't be our production database. Let me know if you agree, and I will post it here for convenience.

1. Download and install [pgAdmin](https://www.pgadmin.org/download/).
2. Open the pgAdmin application.
3. Send me your public IP address so I can whitelist you on the database network settings.
4. Go to Object > Create > Server. A dialog should pop up.
5. Go to the General tab, and enter a local name for the server.
6. Go to the Connection tab, and fill in the settings table. 
* Host name/address: postgres-develop.postgres.database.azure.com
* Port: 5432
* Maintenance database: postgres
* Username: internado
* Password: <ask me for this>
7. Click save.

That's it! You should have a postgres instance that you can expand in the Browser on the left. I have created a new database called internado, and within it there is a table called job. To access this expand Servers > {server name} > internado > Schemas > public > Tables, and then right click job and click Query Tool. This should open a window where you can query the database. 

Please let me know if there is any problem with these instructions or you are having trouble. 