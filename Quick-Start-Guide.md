## The Program

The scenario runs on the Operations Dashboard program provided for free. However for all services to work ArcGIS for server is also needed. In our case all programs and services run via localhost. Therefore the application can only be run on the computers of the developer.

## The user interface
In front of you the application is opened and running. The application interface is created in the Operations Dashboard program. This program is still in development so not all the wanted interface features could be implemented. Therefore the visible interface is not the desired user interface but the minimum viable solution. The desired user interface is described in chapter 4: User Interface.

## The use of the application
This is a small explanation of the available widgets in the application. The interface is shown in image 1 below.

![1](https://cloud.githubusercontent.com/assets/16044518/12169975/3477f7aa-b53d-11e5-84e2-fa984af9cf94.PNG)
Image 1: The user interface

Click the link to enlarge the picture: 
https://cloud.githubusercontent.com/assets/16044518/12169975/3477f7aa-b53d-11e5-84e2-fa984af9cf94.PNG

- On the left of the screen a widget is visible which shows all the sensors in the chemical plant. It shows the name of the sensor, the pressure, if the sensor is working correctly (id the value is set to 1, it is working correctly) and on which pipe the sensor is located. Double clicking on a sensor in the list highlights its location in the map widget called sdss plant.

- At the top right of the screen a small map called overview is visible. This is the overview map of the whole chemical plant. In a real life implementation of the program the user would most likely have at least two screens. In that situation the total right side widget should be on a second screen.

- Below the overview map there are two widgets. The upper widget shows a list of people inside the geofences. In our application a geofence is a zone in which workers might be in potential danger. Geofences can be activated or deactivated by the controller. When no one is inside a danger zone, the widget is empty.

- The lowest screen at the right shows which sensors have a dangerously high or low pressure. When a sensor is detected the operator can decide if a safety zone (geofence) is needed. The operator can choose between three levels for the danger danger zones. Each level activates a progressively larger geofence . Clicking on the button (image 2) will activate the geofence. Clicking on the small arrow at the right will select another danger level. When the widget is empty there are no sensors with a dangerous pressure.




- The middle map is the work environment of this application. There can be done different things in the middle screen.
1. clicking in the main screen on a person, pipe or facility gives information conform it’s id, name, normal pressure        enz.

2. The colour of the sensor shows if the sensor has a dangerous pressure. If a dot is red it will be shown in the   right screen. When clicking on the picture below this, a small geofence is activated. If you want to turn of the geofence click it again. When you click on the small arrow on the side a bigger Geofence can be selected.

3.	When a geofence is active every person who is entering the area, or is inside the area will pop up in the middle screen. When a gear level is less than the necessary danger level, an e-mail notification is sent to the person incide the geofence

4.	The doors on the map are standard closed to protect vulnerable installations. If a person wants to access these areas, the controller needs to open the door. Because this is a simulation, persons will not wait for a closed door but run right through it.



## The programmed scenario

Imagine your shift just started at the chemical plant. Everything looks normal. A worker wants to access an closed area so stay alert and open the door in time!

The pressure in a sensor gets dangerously high and turns red. It shows up in the right image. It is so dangerous that you must activate a level 2 geofence. 

The person who just entered the ‘danger zone’ (geofence) gets a warning message to leave the area. Automatically a repairman will get a message to fix the problem and leaves the mess hall.

After a while the sensor turns green and you can decide to deactivate the geofence. 

The rest of the day went fine and no incidents emerged. You went home reassured the chemical plant still works well.