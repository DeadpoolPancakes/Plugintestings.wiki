#API Key's

##Getting an API Key

###Requirements 

Postman

Chrome

A valid login to Rezi

###Steps

Open postman

Import the collection `Postman Files\API%20KEY.postman_collection.json`

Login to Rezi

Navigate to a person

Take Group Id from url 

Add group id to url in postman collection on request Auth

Go back to chrome

Press F12

Navigate to network in developer console

Type Api in to search 

Refresh page

Look through the results for the group id

Click on this

Look for bear token

This will be a massive string

Copy this

Paste it in to the header authorization on the postman request

Click send

Api key should be returned.
