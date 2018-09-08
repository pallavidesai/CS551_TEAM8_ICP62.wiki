# ICP2

Name: Pallavi Desai

Class ID: 62

Team: 8

Lab ID: 8-2

# Objective:

1.Create your own necessary keys (Nutritionixand IBM Watson text to speech API’s) to complete assignment 

2.Makean application using *url-1 to display following info:Calories and serving weight in grams

3.Use Watson Text to speech API using url-2 to speak out the searched keyword.

### URL-1

https://api.nutritionix.com/v1_1/search/“search string”&results=0:1&fields=*&appId=2a19de89&appKey=5eb41166e105449887b4ad83bdfb3aa0

### URL-2

https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=d6452362-3ff5-430d-8c64-ff9779f4888e&password=4KWHMVfhhzYE&text=”Your search term”

# Result:

* GUI page 1: Burger as search key.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP3/document/GUI1.PNG)

* GUI page 2: Sandwich as search key.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP3/document/GUI2.PNG)

# Approach

1) When user enters search string in input box provided and clicks submit button "getInfo" function is called.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP3/document/body.PNG)

2) Using ng-model input value is fetched from html to script using $scope and is then passed to url as search keyword.
   http.get request return json value. Calorie info and  serving weight info is traced in json and is passed to html <p> 
   using $scope.It is displayed in bootstrap division.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP3/document/calorieGet.PNG)

3) Using ng-model input value which is fetched from html to script using $scope and is then passed to text to speech url 
   as shown below.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP3/document/audio.PNG)

4) Angular JS and bootstrap is included as shown below.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP3/document/bootstrap.PNG)

5) Styling for button and input text field is done using CSS.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP3/document/css.PNG)

# Conclusion

Web page is developed with angular JS and bootstrap framework. It takes any food name as search string and gives calorie info of that food and converts text to speech of search string.  

# References

1) Example code provided in the class.
2) Stack Overflow
3) W3SChools.

