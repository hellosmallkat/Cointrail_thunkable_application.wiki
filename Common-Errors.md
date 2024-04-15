Here is a list of common errors that come up when developing and methods to fix/prevent these errors

# Errors
1. [Reset Blocks](#reset-blocks)
2. [JSON not coming through](#json-not-coming-through)

# Reset Blocks

This is a common error when testing the app using a live test. The errors that causes this is typically when something is being assigned or displayed and there is an issue getting/setting the data.

# JSON not coming through

Another common issue is when getting a JSON from an API call and when the data is being set, it is not there yet the response was correct. To fix this issue, there needs to be a time delay of at least .25 seconds between the request and the setting of the data.