**Name: Pallavi Desai**

**Class ID: 62**

**Team: 8**

**Lab ID: 8-2**

# ICP4

## Problem Statement

Create an android app that takes username and password and do validation.Provide translate activity so that the user will be able to select any two of the available languages one as his source and the other as the target language to be translated to.Create a logout button in translate page to take back the user to login page.

## Approach

Activity is an application component that provides a screen with which users can interact in order to do some tasks.
Translate app includes two activity.

### Login Activity:

Username and password is fetched from EditTest using findViewByID and are converted into strings and validation is made using "equals".If validation is successful instance of intent is created. Intents are used to signal to the Android system that a certain event has occurred.Task which has to performed is specified inside it i.e "LoginActivity.this, TranslateActivity.class" . Method startActivity() is called which will start instance of intent.Hence will be redirected to translate page.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/LoginActivity.PNG)

### Translate Activity:

There is a spinner in UI which user has to select. Once user press translate button translateText() function is called. Spinner value is fetched using spinner.getSelectedItem() and is converted to string and is being passed to API accordingly.


![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/GettingSpinnerValue.PNG)

After that request is being prepared and API is sent to http client.Once we get response from URL onResponse() will be called where we will get JSON object and we will convert it to string and put it to outputTextView.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/TranslateResult.PNG)

Code snippet below shows how UI elements are set in android XML.Its pretty straight.Spinner properties are set as shown below.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/SpinnerXML.PNG)

In below code snippet we can see how Edittext element which are being used in login page are designed using XML.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/Loginxml.PNG)

### Logout

I created a menu item "logout" which is inflated on creation of menu which will be created on creation.
On logout button is click action logout() is called which creates a intent instance and it will define transition form translate activity to login activity.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/LogoutActivity.PNG) 

## Result

Login Page:

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/login.PNG)

Translate Page: With spinner

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/spinner.PNG)

Translate Page

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/convertion.PNG)

Logout icon

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP4/documents/logout.PNG)


 


# Answers for questions asked in class:

## Differentiate –Linear, Framed, Relative & Constrained layouts.

### Linear Layout:

Linear layout is designed to placing controls one by one in a single row or column i.e in either horizontal or vertical layout. 
This is convenient layout method for creating forms.

### Relative Layout:

Relative Layout is designed to place controls in relation to each other. 
We can set a control to be positioned “above” or “below” or “to the left of” or “to the right of” another control, referred to by its unique identifier. 

### Framed Layout:

Frame Layout to load child one above another, like cards inside a frame, we can place one above another or anywhere inside the frame.Placeholder on screen that can be display in one view.

### Constrained Layout

Constraint Layout is like Relative Layout but in this it uses relations to position widgets and also to size widgets.
It also has additional flexibility. Constraint Layout is designed to optimize and flatten the view hierarchy of layouts by applying some rules to each view to avoid nesting.

## Differentiate –implicit and explicit intent. 

### Explicit Intent:
 
Explicit intent names the component.It is used to call fixed component when you do not want to give user that control to call whatever he/she needs.If developer specifically know which component to call explicit intent is used.

### Implicit Intent: 

Implicit Intents have not specified a component.Here Android system searches for all the options which are registered for specific action and user gets to choose which component to be called.

## Do the android apps have main()?

There is no "main()" method to be written for android by developer.But like main() method in java there is the Android framework class android.app.ActivityThread.
The main entry point to the execution of the application is encapsulated within the framework.
Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method to be written by developer specifically.





