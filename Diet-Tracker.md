### Introduction
Diet Tracker is an expansion for Alexa (a skill) which let its users to track their nutrition habits, set goals (for example the number of calories to be consumed per day) and get an indication based on all the collected data. In difference from existing nutrition tracker apps in which the tracking is done manually, the tracking process using Diet Tracker is much simpler, the user can simply shout into the air: "Alexa, tell Diet Tracker I ate one cup of rice" and it will be documented with all the appropriate nutrition values. All the information stored can be sent as detailed email to the user when Diet Tracker is asked to do so.
In addition, Diet Tracker itself can use the tracked data to calculate BMI, perform drive fitting testing (based on alcohol percentage in blood estimation) and even give tips for the user regarding better eating habits. 

### Detailed explanation and examples

* document food eaten and question Diet tracker about it:

  The app lets you record the food you eat. By saying to it what did you eat it saves it in its database with all its 
  nutrition values. The values are from the usda database and diet tracker access it  according to the food recorded.
  You can ask the app "what did I eat" and it will tell everything you have eaten today and the amount of each food.

  ![Imgur](https://i.imgur.com/BO7B0pI.png)
  
  and querying:
  
  ![Imgur](https://i.imgur.com/zEdb5AZ.png)
  

* document drinks and question Diet Tracker about it:

  The same above can be used with drinking. The app records your drinks and their amounts, and also their nutrition values 
  according the usda database.
  You can question it about the drinks you had today by asking it "How much cups of water i drank today" for example.

  ![capture](https://user-images.githubusercontent.com/22839039/51633370-2d5b8100-1f5a-11e9-82ae-47981ba2b419.JPG)
  
  It also works with soft drinks for example:

  ![Imgur](https://i.imgur.com/72UYEsP.png)

* record cigarettes smoked and set a limit:

  Diet Tracker lets you keep track of your smoking habits. You can tell it you smoked a cigarette and ask how much you 
  smoked today.
  You can also set daily limit for cigarettes to smoke.

  ![capture](https://user-images.githubusercontent.com/22839039/51633736-081b4280-1f5b-11e9-8f0f-077ce6cd3752.JPG)

  ![capture2](https://user-images.githubusercontent.com/22839039/51633735-081b4280-1f5b-11e9-8932-7beb21483003.JPG)
  
  issues:
  [#60](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/60)
  [#62](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/62)
  [#69](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/69)

* set/ get user info: weight, height , age, blood pressure:
  
  The app saves information about the user like weight, height, age and blood pressure if the user wants to record it to 
  keep track of it.

  ![capture](https://user-images.githubusercontent.com/22839039/51634059-ed959900-1f5b-11e9-83b7-f09d57cc9f2e.JPG)

  issues:
  [#60](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/60)
  [#63](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/63)
  [#69](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/69)
  [#79](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/79)

* set/ get user goals: proteins, carbs, fats, clories, weight, and get indication from alexa:
  The app lets you keep track of your daily nutrition values and weight by setting goals and asking about your progress.

  ![capture](https://user-images.githubusercontent.com/22839039/51634368-bffd1f80-1f5c-11e9-822b-6317db0f34d0.JPG)

  ![untitled](https://user-images.githubusercontent.com/22839039/51635525-a4474880-1f5f-11e9-9561-9b165d736422.png)

  issues:
  [#61](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/61)
  [#75](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/75)

* BMI calculator:

  By asking diet tracker "what is my bmi", it calcultes you bmi using the height and weight you provided.
  In case of missing info the app would inform you.

  ![untitled](https://user-images.githubusercontent.com/22839039/51635476-88dc3d80-1f5f-11e9-9254-3fdeb900d962.png)

  issues:
  [#76](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/76)

* document alcoholic drinks and check if the user is fit to drive:

  By saying cheers with some alcoholic drink, you can record your alcoholic drinking, and according to you age and weight 
  check if you fit to drive.
  
  
  issues:
  [#57](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/57)
  [#58](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/58)
  [#65](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/65)
  [#81](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/81)

* send emails to the user with daily and weekly statistics:

  By asking the app for daily or weekly reports, you can get detailed reports to your mail about the last day or week, 
  including what did you eat, how much did you drink, smoked and etc.
  "Send me an email" for daily report and “Send me weekly report” for weekly report

  ![untitled](https://user-images.githubusercontent.com/22839039/51635678-0e5fed80-1f60-11e9-9ceb-72f51b801f82.png)

  issues:
  [#43](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/43)
  [#52](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/57)
  [#56](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/57)

* send email to the user with graph describing weight progress:

  You can get an email with graph describing your weight progress in the past 2 weeks by saying “Report my weight 
  progress”. 

  ![untitled](https://user-images.githubusercontent.com/22839039/51635789-49fab780-1f60-11e9-97cf-c609d396b42e.png)

  issues:
  [#84](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/84)

* time sensitive promps:
 [#77](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/77)
 for example:
  
  ![Imgur](https://i.imgur.com/gwixik6.png)

 also diet tracker has active questioning:

 ![Imgur](https://i.imgur.com/8VSSuBI.png)

* notify the user with tips for right eating behavior:
 [#104](https://github.com/TechnionYP5779/Team5-Fitnesspeaker/issues/104)

 for example:
 
 ![Imgur](https://i.imgur.com/fjcSDQK.png)





