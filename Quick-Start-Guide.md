## The Program
Because we have used ArcGIS for server with the GeoEvent Extension we have not created a QGis plugin. The ArcGIS software needs to be installed on the computer of the user so the testing will happen on the computer of the developers.

## The user interface
In front of you the application is opened and running. The application interface is created in the Operations Dashboard program. This program is still in development so not all the wanted interface features could be implemented. Therefore the visible interface is not the desired user interface but the minimum viable solution. The desired user interface is described in chapter 4: User Interface.

## The use of the application
This is a small explenation of the available widgets in the application. The interface is shown in the picture below.

- On the left of the screen a widget is visible which shows all the sensors in the chemical plant. It shows the name of the sensor, the pressure, if the sensor is working correctly (1 is working) and on which pipe the sensor is located. Double click on a sensor highlights its location on the map in the middle.

- At the top right of the screen a small map is visible. This is the overview map of the whole chemical plant. When there is an emergency and the operator pans to it, the map shows the bigger picture. In the real situation the total right side widget should be on a second screen.

- The screen below the map shows when a person is inside a geofence. In our application a geofence is a zone that could be dangerous. And could be activated or deactivated by the controller. When no person is inside a danger zone, the screen is empty.

- The lowest screen at the right shows which sensors have a dangerously high or low pressure. When a sensor is detected the operator can decide if a safety zone (geofence) is needed. The operator can choose for a 1, 2 or 3 danger zone. Clicking on the round image will activate the geofence. Clicking on the small arrow at the right will select another danger level. When this screen is empty there are no sensors with a dangerous pressure.

- The middle map is the work environment of this application. There can be done different things in the middle screen.
1. clicking in the main screen on a person, pipe or facility gives information conform it’s id, name, normal pressure        enz.

2. The colour of the sensor shows if the sensor has a dangerous pressure. If a dot is red it will be shown in the   right screen. When clicking on the picture below this, a small geofence is activated. If you want to turn of the geofence click it again. When you click on the small arrow on the side a bigger Geofence can be selected.

3.	When a geofence is active every person who is entering the area, or is inside the area will pop up in the middle screen. When a gear level is less than the necessary danger level, an e-mail notification is sent to the person incide the geofence

4.	The doors on the map are standard closed to protect vulnerable installations. If a person wants to access these areas, the controller needs to open the door. Because this is a simulation, persons will not wait for a closed door but run right through it.

![1](https://cloud.githubusercontent.com/assets/16044518/12169975/3477f7aa-b53d-11e5-84e2-fa984af9cf94.PNG)
The user interface

Click the link to enlarge the picture: 
https://cloud.githubusercontent.com/assets/16044518/12169975/3477f7aa-b53d-11e5-84e2-fa984af9cf94.PNG

## The programmed scenario

Imagine your shift just started at the chemical plant. Everything looks normal. A worker wants to access an closed area so stay alert and open the door in time!

The pressure in a sensor gets dangerously high and turns red. It shows up in the right image. It is so dangerous that you must activate a level 2 geofence. 

The person who just entered the ‘danger zone’ (geofence) gets a warning message to leave the area. Automatically a repairman will get a message to fix the problem and leaves the mess hall.

After a while the sensor turns green and you can decide to deactivate the geofence. 

The rest of the day went fine and no incidents emerged. You went home reassured the chemical plant still works well.
