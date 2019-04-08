## Here is our searching algorithm's pseudo code:
* suppose the input is _portion_name_ : 
1. Perform the following queries:

1.1 `https://api.nal.usda.gov/ndb/search/?format=json&q=portion_name&ds=Standard%20Reference&sort=r&max=5&api_key=Unjc2Z4luZu0sKFBGflwS7cnxEiU83YygiIU37Ul`

1.2 `https://api.nal.usda.gov/ndb/search/?format=json&q=portion_name+ "raw"&ds=Standard%20Reference&sort=r&max=2&api_key=Unjc2Z4luZu0sKFBGflwS7cnxEiU83YygiIU37Ul`


2. Sort the result list by match words<->non-match words rate (giving priority for "raw" appearance)
grading: 
- The base rate will be (number of matching words)/(total words - paranthesis will not be included)
- If the quantity unit given by the user has a convertion, containing "raw" will add 1 to the rate.
- Else, (For example, the quantity unit "slice") will add 1/3 to the rate.

3. For every result's element, by descending order, perform: if the element has a matching quantity units- return it.
4. If there is no element with matching quantity units, and it holds the pre-defined string-matching threshold, try to convert using our Convertion-mechanism.
* The threshold - 1/3