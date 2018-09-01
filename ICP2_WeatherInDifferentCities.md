# ICP2

Name: Pallavi Desai
Class ID: 62
Team: 8
Lab ID: 8-2

## Objective:

To develop web application with following features

1.The page should have two text fields that takes state code for example: MOand city name: Kansas City

2.Pass those values and display weather details ofthe city like temperatureand weather condition for next 5 hours.

## Result:

Below I have attached screenshots of web page.

### 1) Plane GUI Page

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/GUIBasic.PNG)

### 2) State:MO City:Kansas

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/GUIKS.PNG) 

### 3) State:FL City:Florida

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/GUIFL.PNG)

## Approach:

1) We are taking state name and city name from Input text boxes by using document.getElementById.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/ViewHTMLComment.PNG)

2) We are passing these Javascript variables to URL which is redirected to JSON.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/Module%26Controller.PNG)

3) Using $http.get we are retrieving it and required object is fetched and stored in an array and is being passed to with the help of scope.The scope is the binding part between the HTML (view) and the JavaScript (controller). The scope is an object with the available properties and methods. The scope is available for both the view and the controller.

4) In html simple table with css is created and the array which is being passed by scope is displayed.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/ViewHTMLComment.PNG)

5) CSS is written for table , button. Below is screenshot illustrating that.

### CSS for Button
![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/buttonCSS.PNG)

### CSS for table
![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP2/Documents/TableCss.PNG)

## Conclusion

A web page is developed which takes state name and city name as input and displays weather conditions of last 5 hours.
Angular JS, HTML5 , CSS3 are being used to develop this web page.

## References

1) Example code provided in the class.
2) Stack Overflow
3) W3SChools.