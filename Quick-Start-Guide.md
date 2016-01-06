Provide simple step by step instructions on how to use the plugin.
Start with details for loading the scenario, and setting it running.
Give an example of one task that demonstrates the plug-in use.
Because we have used ArcGIS for server with the GeoEvent Extension we have not created a QGis plugin. Because this software needs to be installed on the computers the testing will happen on the computers of the developers.

On the screen you see the Operations Dashboard. This is the program where the user interface is created. This is not the desired user interface but the minimum viable solution. The desired user interface is visible in chapter 4. Interface.

On the left, a screen with all the sensors is visible.

On the right, the upper map is a small overview map of the whole fecility. In the real situation this right bar should be on a sepporated screen. 

The middle overview shows when a person is inside a Geofence. In this application a Geofence is an area that is marked as a danger zone. When there is no person in a Geofence the screen is empty. Maybe pan to a person

The lowest view shows which sensors have a dangerously high and low pressure. When there is no pressure in danger, the screen is empty.

What can this application do?
1. clicking twice on the presseure sensor makes the large screen pan to the selected sensor

2. clicking in the main screen on a person, pipe or facility gives information conform it’s id, name, normal pressure enz.

3. The colour of the sensor shows if the sensor has a dangerous pressure. If a dot is red it will be shown in the right screen. When clicking on the picture below this, a small geofence is activated. If you want to turn of the geofence click it again. When you click on the small arrow on the side a bigger Geofence can be selected. 

4. When a geofence is active every person who is entering the area, or is inside the area will pop up in the middle screen. When a gear level is less than the necessary danger level, an e-mail notification is sent to the person incide the geofence

5. The doors on the map are standard closed to protect vulnerable installations. If a person wants to access these areas, the controller needs to open the door. Because this is a simulation, persons will not wait for a closed door but run right through it. 