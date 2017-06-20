# Welcome to the Rezi Integration wiki!

### What these files are for

The files contained within this repo are to be used for integrating Rezi in to customers websites.

### What this guide is for

To help understand and use the files contained here to complete Rezi web integrations.

### About the feed

The feed from Rezi is in JSON format.

A search request will be pointed at this url  https://api.dezrez.com/api/simplepropertyrole/search?APIKEY=apikeygoeshere

You will need to include two headers which are

'Rezi-Api-Version' : '1.0',

'Content-Type' : 'application/json'

You will also need to pass through some data to return the results, These are below

BranchIdList:[],
MinimumPrice:,
MaximumPrice:,
MinimumBedrooms:,
PageNumber:,
PageSize:10,
MarketingFlags: ["ApprovedForMarketingWebsite"]

This will then return the search results.

For the full details you will need to request the feed from https://api.dezrez.com/api/simplepropertyrole/'+role id+'?APIKEY=’

You will also need to pass the same headers for this part of the feed.
