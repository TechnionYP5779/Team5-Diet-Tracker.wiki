### Part 1: check whether Alexa can ask the user yes/no question, or ask the user 2 questions in one intent

#### AMAZON.YesIntent and Amazon.NoIntent:

We’re always looking for ways to increase skill dialog accuracy for Alexa. In that pursuit, in March 2018, Amazon announced an update to Alexa Skills Kit (ASK) dialog management features. This update lets you use the built-in Yes/No intents side-by-side with dialog management (slot elicitation, slot confirmation, and intent confirmation), which was not previously supported.  This allows you to create more natural conversations with your users.
The AMAZON.YesIntent and AMAZON.NoIntent are useful for handling a “yes” or “no” utterance while improving dialog accuracy and creating more natural voice-first experiences. 

As an example, here’s a use case where we are considering a skill for planning trips that uses a dialog model for the PlanMyTrip intent. This dialog collects slot values for the starting city (fromCity), destination city (toCity), date (travelDate), and other variables. The dialog is configured to require slot confirmation for the fromCity slot.

This skill could also include AMAZON.YesIntent and AMAZON.NoIntent to get yes/no responses completely outside of the dialog:

**User:** Ask Plan My Trip to start a new trip leaving from Seattle. (This invokes the PlanMyTrip intent and fills the 
fromCity slot with the value “Seattle”.)

**Alexa:** You said you are leaving from Seattle, right? (Confirmation prompt for the fromCity slot.)

**User:** Yes. (Because the user is in a dialog currently requesting slot confirmation, this “yes” response is used to 
confirm the fromCity slot value.)

…(additional steps within the dialog to collect and confirm the remaining slots for the PlanMyTrip intent. Once the 
dialog is complete, the skill fulfills the user’s request by sending the final response for PlanMyTrip.)

**Alexa:** I’ve saved your trip. Do you want to create another trip? (Since the previous dialog was complete, the 
user’s response to this question is outside the dialog and not related to the PlanMyTrip intent.)

**User:** Yes. (Since the user is not within a dialog at this point, this response invokes AMAZON.YesIntent.)

Skill handles AMAZON.YesIntent appropriately…

These improvements let you take advantage of the code simplifications offered by dialogs without giving up useful design features like the Yes/No intents.


#### Dialog model:

The dialog model, can help to improve the accuracy and the comfort of the session with the Alexa. There are four components to the dialog model:

1) **Required slots and prompts:** A required slot represents information that your skill must have in order to fulfill the user's request. For instance, the PlanMyTrip intent requires, at a minimum, the starting city (fromCity), destination city (toCity), and date (travelDate) to save trip details to a list. You can control the order in which Alexa asks for the slot values.

2) **Slot confirmation prompts:** You can optionally designate a required slot as requiring confirmation. This means that the user must also confirm the slot value with a yes/no response before proceeding. Use confirmation sparingly, as users may find it annoying to be asked for confirmation frequently.

3) **Intent confirmation prompts:** You can specify that the entire intent requires confirmation. This is common for skills that order products or make reservations. A confirmation prompt typically repeats back to the user all the information previously provided for the user to confirm. Again, use confirmations sparingly to avoid annoying users.

4) **Slot validation rules and prompts:** You can configure a set of validation rules that the slot value provided by the user must pass to be considered valid. If the value fails validation, Alexa can use your prompts to ask for a corrected value. You can use slot validation rules with both required and non-required slots.


#### Yes/No Intents in Dialog Model:

if we want that the Alexa will be able to ask several yes/no questions, there is a one mainly way to do so. 
One of the ways would be to keep the state or a question in the self.attributes. That is some kind of session variables which is shared between intents and wiped out once the user ends using a skill.

For example, you can store there the last question you have asked the user by self.attrbiutes["lastQuestionID"] = questionId or a current "level". Then, once your "Yes/No" intent has been triggered you can use that value and decide what to do next.

To sum up, we can ask yes\no questions with the Alexa but we will need to save the question in our program if we want to ask several questions. Also, we can expand our interactivity with the dialog component that improve the session accuracy, and we should check in which of our intents we need to add this option.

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