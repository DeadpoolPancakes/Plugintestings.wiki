#Troubleshooting

###{{Property.RoleId}}

If you are seeing this on the page when loaded in the browser it usually means that the angular file is not being loaded correctly or the angular search is broken. ( which wont be the case if you leave it alone )

### angular showing before page is fully loaded

If when loading the page before the data is displayed you see something like {{Property.RoleId}} and then it loads this means that it is loading a bit slow and could be down to a few reasons. One work around for this is to hide the body of the page until the angular itself has loaded.