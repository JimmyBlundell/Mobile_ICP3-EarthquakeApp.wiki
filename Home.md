Welcome to the Mobile_ICP3-EarthquakeApp wiki!

Hi! Welcome to the Mobile ICP3 wiki. In this ICP, we learned how to use some important aspects of Android programming such as fetching and parsing JSON data from APIs, handling errors, using a ListView, and more!<br><br>
Let's start off with some code here:<br><br>
![](https://github.com/JimmyBlundell/Mobile_ICP3-EarthquakeApp/blob/master/app/screenshots/earthquake-activity-code.png)<br>
![](https://github.com/JimmyBlundell/Mobile_ICP3-EarthquakeApp/blob/master/app/screenshots/queryutils-code.png)<br><br>
The first image depicts the EarthquakeActivity code. In this, all we were responsible to do was to create a new intent to view the earthquake URI and launch a new activity. It only took two lines of code and can be seen directly under the "TODO" portion in yellow.<br>
In the next image, you see the QueryUtils.java class. This is where the bulk of our work was from. Everything within the try{} block was a task of ours (lines 45-79). This code is responsible for making the HTTP request to the URL, grabbing the data from the API, and then parsing that data and appending said data to our "Earthquakes list" which we display on the home screen of the application. There are two different catch blocks: one for parsing errors, and the other that catches any exceptions that may arise when taking that data, splitting it up, and appending it to the list.<br><br>
Now, for the images of the application:<br>
![](https://github.com/JimmyBlundell/Mobile_ICP3-EarthquakeApp/blob/master/app/screenshots/earthquake-homepage.png)<br>
This is the home page that contains recent earthquakes that we found when we parsed the data given to us from the API. If you click on one of the items in the ListView, it will redirect you to a page like this:<br>
![](https://github.com/JimmyBlundell/Mobile_ICP3-EarthquakeApp/blob/master/app/screenshots/earthquake-redirect.png)<br>
This is the official earthquake.usgs.gov website that contains rich data about the particular earthquake you selected!<br><br>
And lastly, as usual, a video going over a demonstration:<br>
[Earthquake App Demo Video](https://youtu.be/O8VsUlkOXwU)
