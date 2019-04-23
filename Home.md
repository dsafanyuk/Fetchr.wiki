Welcome to the Fetchr wiki!

# General info 
Fetchr runs on Node.js

Before running make sure you have Node + NPM installed.

In `/api` and `/client` directories run the command `npm install`
* This will install all necessary packages for Fetchr to run


***

## Admin Page

You'll need to make sure you have an S3 bucket set up (used to store product images)


## Database info

Database type: MySQL
We have two schema scripts:

* [One that generates the schema](https://github.com/Dsafanyuk/Fetchr/blob/master/EmptyDB.sql)
* [One that generates Schema + fluff data](https://github.com/Dsafanyuk/Fetchr/blob/master/EmptyDB.sql)

Product lists are generated automatically for both files.