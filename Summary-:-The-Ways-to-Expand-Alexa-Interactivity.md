### Part 1: check whether Alexa can ask the user yes/no question, or ask the user 2 questions in one intent

##### AMAZON.YesIntent and Amazon.NoIntent:

The AMAZON.YesIntent and AMAZON.NoIntent are useful for handling a “yes” or “no” utterance while improving dialog accuracy and creating more natural voice-first experiences. 


##### Dialog model:


##### Yes/No Intents in Dialog Model:

if we want that the Alexa will be able to ask several yes/no questions, there is a one mainly way to do so. 
One of the ways would be to keep the state or a question in the self.attributes. That is some kind of session variables which is shared between intents and wiped out once the user ends using a skill.

For example, you can store there the last question you have asked the user by self.attrbiutes["lastQuestionID"] = questionId or a current "level". Then, once your "Yes/No" intent has been triggered you can use that value and decide what to do next.

More info in the links below.

Relevant Links:

[1] -  https://developer.amazon.com/blogs/alexa/post/2a70a910-7083-423a-bc12-ea1ae9f5e5a2/using-yes-no-intents-with-dialog-management

[2] - https://stackoverflow.com/questions/48659063/alexa-skill-with-multiple-yes-no-questions

[3] - https://developer.amazon.com/blogs/alexa/post/ea90c23d-42e2-46ee-8a2f-0df749030a3b/amazon-yesintent-and-amazon-nointent-now-compatible-with-ask-dialog-management-features

### Part 2: Find whether it possible to speak to alexa in different ways

#### Languages:

##### Alexa's Current Languages:

A skill can support a single language, or any combination of the available languages: 
English (AU), English (CA), English (IN), English (UK), English (US), French (CA), French (FR), German (DE), Italian (IT), Japanese (JP), Spanish (ES), Spanish (MX).
Unfortunately, Hebrew is still impossible for her to speak.
The general idea for speaking with alexa, is a summary of the link given below, and we will briefly summarize here:
* Design a voice user interface for the language you want to support.
* Include logic in your code to check incoming requests (IntentRequest, LaunchRequest, and SessionEndedRequest) for the user's language and respond in the correct language.
* Deploy your updated code to the relevant endpoints (North America, Europe and India, and Far East)
* Configure the skill in the developer console with the new endpoints, the new voice user interface, and other language-specific information.
* Test the new language version of your skill & Configure the distribution for your skill.

##### Alexa's New Languages:
Our goal is to make the Alexa accessible for hebrew-speaking users, and therefore we further checked it (link 2).
There was an attempt to do it, using the IBM Text to Speech service (TTS) provides an Application Programming Interface (API) that uses IBM's speech-synthesis capabilities to convert written text to natural-sounding speech. We will overview this direction.

##### Alexa's Words in Foreign Language:
We will use **phonemes** to speak in the hebrew language, for example "Havita" for omelet. It provides a phonemic/phonetic pronunciation for the contained text.
Moreover from the Amazon ssml reference:
![](https://i.imgur.com/I9aRljJ.jpg)
and moreover can be seen in the link given below (4).



##### User's languages:
Users who interact with Alexa in a particular language can use skills that support that language. For example, a user might set their Alexa device to use German.


Relevant Links:

[1] - https://developer.amazon.com/docs/custom-skills/develop-skills-in-multiple-languages.html

[2] - https://www.hackster.io/sparkgene/how-to-make-alexa-speak-your-language-24c091

[3] - https://stackoverflow.com/questions/42170495/how-can-alexa-pronounce-something-in-english-while-using-german-in-skill-setting

[4] - https://developer.amazon.com/docs/custom-skills/speech-synthesis-markup-language-ssml-reference.html#phoneme