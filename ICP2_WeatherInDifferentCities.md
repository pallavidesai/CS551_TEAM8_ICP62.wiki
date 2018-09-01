**In ICP2 we have created single page application.**

Problem Statement:
1.The page should have two text fields that takes state code for example: MOand city name: Kansas City
2.Pass those values and display weather details ofthe city like temperatureand weather condition for next 5 hours.

Result:
Below I have attached screenshots of web page.

1) Plane GUI Page

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/GUIBasic.PNG)

2) State:MO City:Kansas

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/GUIKS.PNG) 

3) State:FL City:Florida

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/GUIFL.PNG)


Main logic and the data objects that constitute to the main functionality is Module.
Below i have attached screenshot of it.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/ModuleWithComments.PNG)

Logic:
1) We are taking state name and city name from Input text boxes by using document.getElementById.

https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/ViewHTMLComment.PNG

2) We are passing these Javascript variables to URL which is redirected to JSON.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/Module%26Controller.PNG)

3) Using $http.get we are retrieving it and required object is fetched and stored in an array and is being passed to with the help of controller.

4) In html simple table with css is created and the array is which is being passed is displayed.

https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/ViewHTMLComment.PNG

5) CSS is written for table , button. Below is screenshot illustrating that.

CSS for Button
![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/buttonCSS.PNG)

CSS for table
https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/TableCss.PNG

  
