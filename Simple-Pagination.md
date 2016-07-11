#Simple Pagination

## What it does
Simple pagination is a js file that is integrated in the Rezi plugin that adds the pages functionality to the wwebsite. It uses parameters set in the js file to go through the pages of the property results. The css is used for the styling of buttons and conatains multiple themes which are set in the plugin js file when SimplePagination is called.

##Includes
SimplePagination.js

SimplePagination.css

##How it works
This is the script used to call pagination function, Already included in the search.js file
`$('#pages').pagination({
items: data.TotalCount,
itemsOnPage: data.PageSize,
cssStyle: 'light-theme'
});`

`$('#pages').pagination({});` where `#pages` is the id or class of the div that you want to insert the pagination buttons in to.

`items: data.TotalCount,` where `data.TotalCount` is the number of total items returned in the search results

`itemsOnPage: data.PageSize,` where `data.PageSize` is the number of items to display per page

`cssStyle: 'light-theme'` where `'light-theme'` is the desired theme to be set for the pagination items.

##Additional requirements

`hrefTextPrefix: '?page=',`

`hrefTextSuffix: '&proptype=&priceorder=&minprice='+MiniPrice+'&maxprice='+MaxiPrice+'&bedrooms='+MinBed+'',`

You will need to change these parameters to match the information you are receiving from the search form for the particular site. It does have standard ones set in the js file but these may need to be modified.
