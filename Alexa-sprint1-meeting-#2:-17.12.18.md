## Discussing about current progression
We discussed about what we built so far in our project, and then raised two of the main goals we want to reach till the end of the sprint:
* connecting our project to a database, for making "food memorization" to be persistant (last long through a couple of sessions)
* ability to make HTTP requests to our Food-DB (USDA) and parse it to collect data

### Our progress during meeting

During the meeting, we splitted-up to work on our goals:
* Shalev worked to connect us to a FireBase DB
* Shaked worked to make the module of HTTP requests + defined a module for Portion, that will contain data retrivd from the USDA DB.

We managed to make a simple HTTP request to collect data, and tried connecting the DB to the project.

## Progress after the meeting

We managed to progress a lot:
* Shalev managed to connect us to FireBase, made some checks so we saw it works! he also managed to connect us to Alexa from a moblie phone, using an application called "Reverb", which is great because now we can contact 'fitnesspeaker' directly from phone.
* Shaked managed to make HTTP requests, such that given a name of food and its type, we get a Portion object containing the following nutrition-values: 
  * Energy
  * Protein
  * Carbohydrates
  * Fat

(We limited ourselves to these values for sprint1, later on we will hold many nore nutritional-values).

Hopefully, by Wednesday we'll have all of them connected to each other, so we can store and search for data.

### Still need to handle:

We still have some points we have to take care of. Currently, the data we save from queries is stored in "values for 100 gr of product" - we need to define the connections, e.g when one says he ate a banana - we need to know the weight of a banana in order to calculate precisely the numeric values of notritional-values it provides.
I=