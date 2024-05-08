Here is a list of common errors that come up when developing and methods to fix/prevent these errors

# Errors
1. [Reset Blocks](#reset-blocks)
2. [JSON not coming through](#json-not-coming-through)
3. [Too much list/string data](#too-much-list/string-data)
4. [Images not rendering](#images-not-rendering)

# Reset Blocks

This is a common error when testing the app using a live test. The errors that causes this is typically when something is being assigned or displayed and there is an issue getting/setting the data.

# JSON not coming through

Another common issue is when getting a JSON from an API call and when the data is being set, it is not there yet the response was correct. To fix this issue, there needs to be a time delay of at least .25 seconds between the request and the setting of the data.

# Too much list/string data

Another issue that could arise is when a list or string has too much data (duplicates, old data, wrong data, etc) and the issue could be that it is an app variable, meaning available to the whole app, and it was used in a different part and before new data was added, it was not set to an empty list or string.

# Images not rendering

In thinkable, images may not be showing up or rendering correctly after pulling down a new version. To fix this the old asset needs to be deleted and then re-uploaded or rename and reset the image.