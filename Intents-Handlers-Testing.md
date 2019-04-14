Our goal was to test the handlers locally without uploading the code to amazon's server for testing and save time and be more efficient.

To make our tests we tried to use mockito to mock the HandlerInput class which is given as parameter to the handle function in each intent handler. Unfortunately, we couldn't mock this class because we had to mock other classes to (which are used in the function and returned from the HandlerInput methods) and those classes are final.

Mockito supports final classes mocking only from version 2, but it requires to add specific plugin and we had problems adding it: 
![Screenshot from 2019-04-14 20-13-56](https://user-images.githubusercontent.com/22839039/56096512-de3a4200-5ef1-11e9-9913-8d4d3e0bab99.png)
We searched the web for solution but didn't find one.
For now we are going to continue uploading the code for testing but the branch will stay in case a solution is found.  