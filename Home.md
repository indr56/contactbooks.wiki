Welcome to ContactBook Wiki--

Language Used for the Project: JAVA

DEPLOYMENT SERVER: HEROKU

DATABASE USED: HEROKU POSTGRESQL

REQUIREMENTS FOR RUNNING THE PROJECT: REST-API CLIENT (I used ARC(Advanced Rest Client)) 🔗 https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo

LINK_URL FOR HEROKU: https://contactbooks.herokuapp.com

DATABASE TABLE: Contains 3 fields: Email(Primary_Key),Name,Info(for future uses)

Basic Features Of the Contact Book App:

I have developed a basic contactbook app that provides features like Create,Read,Update,Delete(CRUD)
The CRUD API(s) have been implemented by REST-API:

1). Create API: Method used for this API is POST. It Requires both NAME and EMAIL to be provided. INFO can be Null(can be sent through Body in REST-CLIENT)
  Example: https://contactbooks.herokuapp.com/?name=something&email=something@gmail.com

2). Read API: Method used for this API is GET. It Requires either NAME or EMAIL to be provided along with PAGE_NUMBER(for PAGINATION). Since EMAIL is unique so searching by it returns one record. A NAME is assumed to have multiple EMAIL (all of which will be added as different rows).On searching by NAME, hence multiple records would be shown. I have implemented the pagination concept here(default=10).
Example:https://contactbooks.herokuapp.com/?name=indr&pageNumber=1

3). Update API: Method for this API is PUT. It Requires either NAME or EMAIL to be provided(Assumption is only INFO can be modified,hence INFO is passed in body in REST_CLIENT).
Example: https://contactbooks.herokuapp.com/?email=something@gmail.com&info=something

4). Delete API: Method for this API is DELETE. It Requires only EMAIL to be provided.
Example: https://contactbooks.herokuapp.com/?email=something@gmail.com

BASIC AUTHENTICATION: I used environment variables passed in HEADERS in REST_CLIENT

HEADERS IN REST_CLIENT: username=admin,password=admin,content-type=text/plain;charset=UTF-8

UNIT TESTS: All Unit Tests have been added for testing end to end functionality

SCALABILITY: HEROKU POSTGRESQL Enables the APP to be scalable for millions of contacts

LIMITATIONS FACED: Could not add Integration Tests due to Limitations of Heroku
