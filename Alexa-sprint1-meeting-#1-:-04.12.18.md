This wiki summarizes the first meeting of working on the Health-care vocal aid project, 
it was held on Thursday, 04.12.2018, 9AM-16PM.
We focus out our work on Alexa.

##  General details of our user in Amazon-Alexa:
* We've created an Amazon-developer account in https://developer.amazon.com/alexa with the following acoount properties:
  * Email: team5.yearlyproject@gmail.com
  * Password: *********** (contact Shalev (@shalev-kuba) or Shaked (@shaked-sapir) for the real one)

* We've created a temporary Amazon Web-service account in https://console.aws.amazon.com with the following account properties:
  * Email: team5.yearlyproject@gmail.com
  * Password: *********** (contact Shalev (@shalev-kuba) or Shaked (@shaked-sapir) for the real one)

We need to talk to Itay Dabran about creating a user in the AWS, funded by SSDL.

One may want to follow the next guide https://alexa-skills-kit-sdk-for-java.readthedocs.io/en/latest/Developing-Your-First-Skill.html , which leads you step-by-step in the development of skills for Alexa.

We add here a list of dependencies required for each Alexa skill project, that should be added to its pom.xml file:

`<dependency>`<br>
        `<groupId>com.amazon.alexa</groupId>`<br>
	`<artifactId>ask-sdk</artifactId>`<br>
	`<version>2.9.2</version>`<br>
`</dependency>`<br><br>
`<dependency>`<br>
	`<groupId>com.amazon.alexa</groupId>`<br>
	`<artifactId>ask-sdk-core</artifactId>`<br>
	`<version>2.9.2</version>`<br>
`</dependency>`<br><br>
`<dependency>`<br>
	`<groupId>com.amazon.alexa</groupId>`<br>
	`<artifactId>ask-sdk-lambda-support</artifactId>`<br>
	`<version>2.9.2</version>`<br>
`</dependency>`<br><br>
`<dependency>`<br>
	`<groupId>com.amazon.alexa</groupId>`<br>
	`<artifactId>ask-sdk-servlet-support</artifactId>`<br>
	`<version>2.9.2</version>`<br>
`</dependency>`<br><br>
`<dependency>`<br>
	`<groupId>com.amazon.alexa</groupId>`<br>
	`<artifactId>ask-sdk-dynamodb-persistence-adapter</artifactId>`<br>
	`<version>2.9.2</version>`<br>
`</dependency>`<br><br>
`<dependency>`<br>
	`<groupId>com.amazon.alexa</groupId>`<br>
	`<artifactId>ask-sdk-apache-client</artifactId>`<br>
	`<version>2.9.2</version>`<br>
`</dependency>`<br>

### Intro to basic skills

We decided to get knowing of the skills system by following a basic example, based on one introdued in https://github.com/alexa/alexa-skills-kit-sdk-for-java/tree/2.0.x/samples/colorpicker . In this example the user says what is his favorite color, and the system manages his choices, with options to alternate between them on real-time.This skill can be found in our 'developer skill repo' in Amazon, under the name "team 5 demo".
**We noticed that the only Java version that the functions of the skills are supported by is Java 8**, so we should ask the course's staff for their permission to keep in Java 8 for this project.

* We've searched for documentations of the following:
  * request handlers  - https://developer.amazon.com/docs/custom-skills/handle-requests-sent-by-alexa.html
  * class Slot of com.amazon.ask.model.Slot and we encounterd this link: https://medium.com/enpit-developer-blog/alexa-what-are-slots-and-how-to-read-slot-values-ea050047df0c , and we want to check if there are databses of amazone for things like food, which will make the work easier.
  * creating an AWS - https://developer.amazon.com/docs/custom-skills/host-a-custom-skill-as-an-aws-lambda-function.html, on which one can upload a .jar/.zip file of the functions/project to connect it to the desired skill. **We found a very comfortable way to create a .jar file of the project within eclipse, just follow these steps**:
    * configuration step (should be done individually): right-click on project -> _Run as_ -> _Run Configurations_ -> _Maven Build_ -> make sure that the "Base directory" is the correct one, and then in "Goals:" , fill the following command: 
`org.apache.maven.plugins:maven-assembly-plugin:2.6::assembly -DdescriptorId=jar-with-dependencies package` -> _Apply_ ->_Run_. 
    * from now on, every time one wants to create a .jar file of the project: right-click on project -> _Run as_ -> _Maven Build_ . :)
 
Later on, we have played a little with our basic example (didn't change names of files but rather the inner functionality) so it will recognize food instead of colors - we did so in order to get a clue about what kinds of food does Amazon's database contain.
Right now, we have a problem getting info from Amazon's databases (in making the Slot type a built-in type), so we'll make it an issue and once we solve it we can move on.

What we **did** manage to do is:
* make Alexa to save s couple of food-elements in one session
* make it announce that food-sequence, with nice-fluent english description
* created a basis to implement our advanced features on. It worked very nicely, we will upload our work to git's repo soon.

  