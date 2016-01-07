Korte uitleg programma???
## The Program
Because we have used ArcGIS for server with the GeoEvent Extension we have not created a QGis plugin. The ArcGIS software needs to be installed on the computer of the user so the testing will happen on the computer of the developers.
## The user interface
In front of you the application is opened and running. The application interface is created in the Operations Dashboard program. This program is still developing so not all the wanted interface features could be implemented. The visible interface is not the desired user interface but the minimum viable solution. The desired user interface is described in chapter 4. Interface.
## Capabilities of the program
On the left of the screen a widget is visible which shows all the sensors in the chemical plant. It shows the name of the sensor, the pressure and if the sensor is working properly. Double click on a sensor highlights it location on the map.

At the top right of the screen a map is visible. This is the overview map of the whole chemical plant. When there is an emergency and the user pans to it, the map shows the bigger picture. In the real situation the right widget should be on a second screen.

The screen Below the map shows when a person is inside a geofence. In our application a geofence is a zone that is dangerous. When no person is in a danger zone, the screen is empty.

The lowest window at the right, shows which sensors have a dangerously high or low pressure. With this information the operator can decide if a safety zone (geofence) is needed. When this screen is empty there are no sensors with a dangerous pressure.
## Using the program
What can this application do? 1. clicking twice on the presseure sensor makes the large screen pan to the selected sensor
1.	clicking in the main screen on a person, pipe or facility gives information conform it’s id, name, normal pressure enz.

2.	The colour of the sensor shows if the sensor has a dangerous pressure. If a dot is red it will be shown in the right screen. When clicking on the picture below this, a small geofence is activated. If you want to turn of the geofence click it again. When you click on the small arrow on the side a bigger Geofence can be selected.

3.	When a geofence is active every person who is entering the area, or is inside the area will pop up in the middle screen. When a gear level is less than the necessary danger level, an e-mail notification is sent to the person incide the geofence
4.	The doors on the map are standard closed to protect vulnerable installations. If a person wants to access these areas, the controller needs to open the door. Because this is a simulation, persons will not wait for a closed door but run right through it.
## The pre programmed scenario

Provide simple step by step instructions on how to use the plugin. Start with details for loading the scenario, and setting it running. Give an example of one task that demonstrates the plug-in use. 
