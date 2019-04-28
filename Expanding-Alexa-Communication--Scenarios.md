In this wiki, we will present several scenarios that would demonstrate our improvement in the interaction with the Alexa in our skill. we will present one scenario for each intent we expand. The goal of this improvement is to make the skill much more friendly to the user.

#### 1. AddFoodIntent
Until now, when we wanted to tell Alexa that we ate some food, we needed to tell immediately what we ate and how many we ate and with which units in the same message. But, sometimes, the user does not tell the whole information that Alexa needs in the same message. Now, with the use of the dialog option of Alexa skill we can give our information in parts and the Alexa would ask for the parts of information she did not get:

![](https://i.imgur.com/1XQ4IjX.png)

#### 2. AddDrinkIntent
Until now, when we wanted to tell Alexa that we drank water or juice, we needed to tell immediately what we drank and how many we drank in the same message. But, sometimes, the user does not tell the whole information that Alexa needs in the same message. Now, with the use of the dialog option of Alexa skill we can give our information in parts and the Alexa would ask for the parts of information she did not get:

![](https://i.imgur.com/PNzg5ye.png)


#### 3. SetGoalIntent
By far, the intent is required for the Alexa to follow the user's progress in carbs/fats/protein/calories. Therefore, the user asked "set my {Measure} goal to {Number} grams", and then his requested measure was recorded. But, what if the user forgets to mention which measure? or the number of grams required?
Therefore, using the dialog feature, we forced both of the slots to be mandatory, so if he forgets one of them (or even two), he will be immediately asked about it, to complete the picture.

![](https://i.imgur.com/Eqp9WTD.png)

#### 4. HowMuchIDrankIntent
The user is forced to mention the drink he wishes to know how many cups of did he drink. The improvement we added, is to ask the user which drink did he refer to if he didn't clearly say it, and accordingly tell him the requested answer.

![](https://i.imgur.com/semXeIc.png)

#### 5. GetGoalIntent
The intent is required for the Alexa to return the user's progress in carbs/fats/protein/calories. Therefore, the user asked "what is my {Measure} goal", and then his requested measure was returned. But, what if the user forgets to mention which measure?
Therefore, using the dialog feature, we forced the {Measure} slot to be mandatory, so if he forgets it (fats/carbs/proteins/calories), he will be immediately asked about it, to fully satisfy him.

![](https://i.imgur.com/Jg6KtO5.png)

#### 6. SetCigarLimitIntent
By now, in order to set the user's cigar limit, he asked Alexa "set my cigarette limit to {Number}". But, what if the user will wish Alexa to set the limit, but during a smalltalk conversation with it? Therefore, we enabled him to say "set my cigarette limit", and since the {Number} slot is now required to fulfill the intent, he will be asked to complete say the exact limit right afterwards.

![](https://i.imgur.com/Wy0KrT3.png)

#### 7. AddWeightGoalIntent
By far, the intent is required for the Alexa to follow the user's progress in weight. Therefore, the user asked "my weight goal is {Number}", and then his requested goal was recorded. But, what if the user forgets to mention his weight, or if he wants to mention it during a smalltalk with the Alexa? Therefore, using the dialog feature, we forced the {Number} slot to be mandatory, so he will be immediately asked about it, to furfill the intent.

![](https://i.imgur.com/uJLKRJ2.png)