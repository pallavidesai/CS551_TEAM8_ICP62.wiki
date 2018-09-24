**Map Android Application**

**Class ID : 62**

**Name : Pallavi Desai**

# Application Demo:

 https://youtu.be/w-Qh5wRCI0I

# Objective

Objective of this ICP is to:

* Modify the MyMapsActivity class to display user’s current location with a marker.
* Marker should be shown along with coordinate details like latitude and longitude.

# Features

Features of this application are as follows:

* User shall able to see current location when clicked on Display Location button.
* User shall able to recognize his/her current location using marker.
* User Shall able see current Location's Latitude and Longitude when clicked on Marker.

# Approach

MyMapsActivity is the class that extends FragmentActivity. Fragment is  part of activity and it contributes to UI of its own. Fragment activity is used so that code becomes reusable. And it implements OnMapReadyCallback. It calls a interface when map is ready.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/MainClass.PNG) 

Then i defined instances of classes that are necessary for our application GoogleMap mMap, LocationManager manager, Location location, LocationL istener locationListener.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/definition.PNG)

Then in on create function we create instance of SupportMapFragment and call map asynchronously.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/onCreate.PNG) 

Class calls this onMapReady instance when map will be ready.Then we check if our app has permission to access location. If there is no permission we request for access. 

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/OnMapReady.PNG)

Then we get current location using GPS_PROVIDER. Then we get longitude and latitude using location manager.Then we add that to marker.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/Marker.PNG)

Along with it we have to update our code with our new API in following files

* Gradle.properties

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/gradle.PNG)

* Android manifest xml file

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/AndroidManifest.PNG)

* google map api xml file

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/Googlemapsapi.PNG)

# Output:

First page that has Display Location button.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/output2.jpg)

Shows my current location along with Map Coordinates.

![](https://github.com/pallavidesai/CS551_TEAM8_ICP62/blob/master/ICP5/documents/output.jpg)


# References

* Source Code given for ICP
* https://gis.stackexchange.com/questions/92085/google-maps-marker-is-not-getting-displayed



 



