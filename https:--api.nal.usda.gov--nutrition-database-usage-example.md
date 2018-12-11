First, I signed up our application for getting app_id with which we can retrieve informaton from that database.

simple usage example: test case - banana

first, we will need to find the unique id of "banana"
for that purpose we will have to use the following http request:
https://api.nal.usda.gov/ndb/search/?format=**{Format}**&q=**{Food}**&max=**{max_number}**&offset=0&api_key=**{API_Key}**
where:
* Format - describing the desired response format, can be either xml or json.
* Food - the name of the requested food.
* API_Key - the unique key of our app, the key we use is- Unjc2Z4luZu0sKFBGflwS7cnxEiU83YygiIU37Ul

so for this example, we will request: 
https://api.nal.usda.gov/ndb/search/?format=xml&q=banana&max=5&offset=0&api_key=Unjc2Z4luZu0sKFBGflwS7cnxEiU83YygiIU37Ul

then, we will select unique id of the desired food returned from the previous request.
in this example it was 09041.

when we have unique id of food, we can search for its nutritions value by the following request:
https://api.nal.usda.gov/ndb/reports/?ndbno={unique_id}&type=b&format={Format}&api_key={API_Key}
for that example we will request:
https://api.nal.usda.gov/ndb/reports/?ndbno=09041&type=b&format=xml&api_key=Unjc2Z4luZu0sKFBGflwS7cnxEiU83YygiIU37Ul

for more information, visit the full documentation at: https://ndb.nal.usda.gov/ndb/doc/index