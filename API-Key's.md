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

###Example API key
`eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL2F1dGguZGV6cmV6LmNvbS9BcGlLZXlJc3N1ZXIiLCJhdWQiOiJodHRwczovL2FwaS5kZXpyZXouY29tL3NpbXBsZXdlYmdhdGV3YXkiLCJuYmYiOjE0Njc5NjU3NDUsImV4cCI6NDYyMzYzOTM0NSwiSXNzdWVkVG9Hcm91cElkIjoiNDg5ODI4IiwiQWdlbmN5SWQiOiI4Iiwic2NvcGUiOlsiaW1wZXJzb25hdGVfd2ViX3VzZXIiLCJwcm9wZXJ0eV9iYXNpY19yZWFkIl19.8HsZkJLPqWDnpItYlszcwiy9_9dxC3ZVlABqq0mEggI`