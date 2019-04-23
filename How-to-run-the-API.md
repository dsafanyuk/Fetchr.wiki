***
# HOW TO RUN THE API
```
    1.  cd fetcher

    2.  cd api

    3.  npm install

```
Before you make sure you have the database set up, you will have to export your database password as an environment variable so Node can access it.

Environment variables needed:
* `DBHOST` - URL to the MySQL database | **DEFAULT** `127.0.0.1`

* `DBUSER` - user for MySQL database | **DEFAULT** `root`

* `DBPASS` - password to the database

* `SECRET_ACCESS_KEY` - secret key needed for AWS S3

* `ACCESS_KEY` - key need for AWS S3



_for macOs_
```
DBPASS=**YOURPASSWORD** npm start
```

***

_for Win_
```
$env:DBPASS="**YOURPASSWORD** npm start
```
