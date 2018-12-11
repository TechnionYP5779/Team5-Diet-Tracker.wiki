First, I signed up our application for getting app_id with which we can retrieve informaton from that database.

you can find the full documentation at: https://ndb.nal.usda.gov/ndb/doc/index

simple usage example: test case - banana

first, we will need to find the unique id of "banana"
for that purpose we will have to use the following http request:
https://api.nal.usda.gov/ndb/list?format=**{Format}**&lt=**{Food}**&sort=n&api_key=**{API_Key}**
where:
* Format - describing the desired response format, can be either xml or json.
* Food - the name of the requested food.
* API_Key - the unique key of our app, the key we use is- Unjc2Z4luZu0sKFBGflwS7cnxEiU83YygiIU37Ul

so for this example, we will request: https://api.nal.usda.gov/ndb/list?format=json&lt=banana&sort=n&api_key=Unjc2Z4luZu0sKFBGflwS7cnxEiU83YygiIU37Ul
 