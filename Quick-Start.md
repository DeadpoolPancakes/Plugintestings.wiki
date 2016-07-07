#Quick start guide

Download this repo

###Includes

copy these includes and insert in to head of file.

`<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js"></script>`

`<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.min.js"></script>`

`<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular-sanitize.js"></script> `

`<script src="js/simplePagination.js"></script>`

`<script src="js/search.js"></script>`

`<link rel="stylesheet" href="css/simplePagination.css">`


###All

Add `ng-app="propertyApp"` to the body tag


###Search Results

Add `ng-controller="SearchResults"` To the parent where you would like the search results to be displayed

Inside this div add `ng-repeat="RoleId in Property"` to the code you would like repeated for each property in the search results

**eg**

`<div class="row" ng-repeat="RoleId in Property"></div>`

Inside of this add the code for the property itself 

####Images
`<img ng-src="{{RoleId.Images[0].Url}}?width=300"/>`

Width can be set in the url to pull through smaller images than original size, If left blank the image will be returned at whatever size is uploaded to Rezi.

###Full Details

Add `ng-controller="FullDetails"` to the parent element of where you would like to display the property full details
