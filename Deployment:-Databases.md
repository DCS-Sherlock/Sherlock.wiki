The database connection information is stored in the `application-server.properties` file. Please update these properties before deploying your application to point to your H2 Database server.

![The database settings in the properties file](https://i.imgur.com/SC22Kf2.png)

At the moment, only H2 databases are supported for the website.

If a future developer would like to add support for other database vendors, such as MySQL, please visit the Flyway documentation on migrations [here](https://flywaydb.org/documentation/migrations).