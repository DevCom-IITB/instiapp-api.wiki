Client stores user uuid

The client only needs to know the endpoint to get the user profile, and the rest of the API can be navigated with the returned hyperlinks.

### Call flow:
* Client start --> request user profile (detailed) --> request each body followed (from nested links) --> construct news feed
* User clicks on event --> get event (detailed) --> display interested users etc. (if necessary) along with other information ?--> user clicks on a user --> request user (detailed)

### TODO:
Return a flag with followed bodies of the user if the body is a child of another body the user follows to prevent duplicate queries.