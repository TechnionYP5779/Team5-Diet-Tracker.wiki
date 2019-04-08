## Here is our searching algorithm's pseudo code:
* suppose the input is _portion_name_ : 
1. Perform the following query:

`https://api.nal.usda.gov/ndb/search/?format=json&q=portion_name&ds=Standard%20Reference&sort=r&max=20&api_key=Unjc2Z4luZu0sKFBGflwS7cnxEiU83YygiIU37Ul`

2. Sort the result list by match words<->non-match words rate (giving priority for "raw" appearance)
3. For every result's element, by descending order, perform: if the element has a matching quantity units- return it.
4. If there is no element with matching quantity units, and it holds the pre-defined string-matching threshold, try to convert using our Convertion-mechanism.
5. If we didn't manage to get a fine result, repeat the process with the searching flag ds="Branded Food".