Stubhub is an online ticket exchange company which provides a platform for buyers and sellers of tickets for sportings events, concerts, etc.. The stubhub API is able to get data from specific users accounts. Such data includes getting all the ticket listings that a user has made, getting all the payments a user has completed, getting all the tickets a user has sold, and getting all the orders a user has placed. The API has more capabilities, but we are currently only using these for the features of our project.
<br/>
<br/>
In order to search on this project, you must first sign in to a Stubhub account and then make specific searches for that users listings, payments, sales, and orders. 
<br/>
<br/>
When a user signs in and searches for, say, their listings, a list of all their listings will display. This list will show the names of the events whose tickets they are trying to sell. Similarly, if a user searches for their sales and payments, it shows a list of the event names.
<br/>
<br/>
When a user clicks on an iterm in one of these lists, at the bottom of the list a full JSON text version of their listing/sale/payment/order will appear with all the information provided by the Stubhub API.
<br/>
<br/>
Our project is pulling data from a Stubhub account (using their API). We provided the option to use one of our groupmates accounts to generate the data (there is a button for this labeled "Sign in with one of our Stubhub Accounts"), or you may generate the data by signing in by typing your email and password. If you'd like to test manually signing if you don't have a Stubhub, you may use the account with the email: zach@tradehounds.com and the password: password1234. That account currently has two listings. A sample query would be to sign into an account with listings and press "Get All Listings" to generate a list of all the users listings (this is done through a fetch to the API using a get method).
<br/>
<br/>
Heroku: https://wbdv-ticket-project.herokuapp.com
