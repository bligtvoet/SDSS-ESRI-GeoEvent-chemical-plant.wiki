## The programmed scenario

Imagine your shift just started at the chemical plant. Everything looks normal. A worker wants to access an closed area so stay alert and open the door in time!

The pressure in a sensor gets dangerously high and turns red. It shows up in the right image. It is so dangerous that you must activate a level 2 geofence. 

The person who just entered the ‘danger zone’ (geofence) gets a warning message to leave the area. A repairman is sent out to fix the problem and leaves the mess hall.

After a while the sensor turns green and you can decide to deactivate the geofence. 

The rest of the day went fine and no incidents emerged. You went home reassured the chemical plant still works well.

## The Program

The scenario runs on the Operations Dashboard program provided for free. However for all services to work ArcGIS for server is also needed. In this case all programs and services run via localhost, therefore the application can only be run on the computers of the developer.

## The user interface
In front of you the application is opened and running. The application interface is created in the Operations Dashboard program. This program is still in development so not all the wanted interface features could be implemented. Therefore the visible interface is not the desired user interface but the minimum viable solution. The desired user interface is described in chapter 4: User Interface.

## The use of the application
This is a small explanation of the available widgets in the application. The interface is shown in image 1 below.

![dasboard_1](https://cloud.githubusercontent.com/assets/16044499/12172511/9b2c988e-b551-11e5-9861-7996e7ae65be.PNG)
Image 1: The user interface

Click the link to enlarge the picture: 
https://cloud.githubusercontent.com/assets/16044499/12172511/9b2c988e-b551-11e5-9861-7996e7ae65be.PNG

- On the left of the screen a widget is visible which shows all the sensors in the chemical plant. It shows the name of the sensor, the pressure, if the sensor is working correctly (id the value is set to 1, it is working correctly) and on which pipe the sensor is located. Double clicking on a sensor in the list highlights its location in the map widget called sdss plant.

- At the top right of the screen a small map called overview is visible. This is the overview map of the whole chemical plant. In a real life implementation of the program the user would most likely have at least two screens. In that situation the total right side widget should be on a second screen.

- Below the overview map there are two widgets. The upper widget shows a list of people inside the geofences. In our application a geofence is a zone in which workers might be in potential danger. Geofences can be activated or deactivated by the controller. When no one is inside a danger zone, the widget is empty.

- The lowest screen at the right shows which sensors have a dangerously high or low pressure. When a sensor is detected the operator can decide if a safety zone (geofence) is needed. The operator can choose between three levels for the danger zones. Each level activates a progressively larger geofence and each geofence size has its own button (image 2). Clicking on the button (image 1) will activate the geofence. Clicking on the small arrow at the right will select another danger level. When the widget is empty there are no sensors with a dangerous pressure.


![all buttons h](https://cloud.githubusercontent.com/assets/16044499/12172622/583a10d2-b552-11e5-8246-98909a49150d.png)
Image 2: The geofence buttons for the different danger zones

- The middle map is the work environment of this application. Different things  can be done in this large map widget:
    1. Clicking on a person, pipe or facility gives information conform it’s id, name, normal pressure etc.. Please not             
    that if you wish to get information on the facility you need to clink on the boundary of that facility.

    2. The color of the sensor shows if the pressure of that sensor is reaching either dangerously high or low levels. As   
    mentioned earlier if a sensor is above or below a set pressure it will be shown in a separate widget as well. A  
    geofence can also be activated in the map by clicking on a sensor, a popup will appear along with one of the buttons 
    from image 2. If you wish to choose a different danger level you can navigate through the buttons in the popup in the 
    same way as in the widget which reports sensor warnings. To deactivate the geofence click on the same button that you 
    used to create the geofence. 

    3. Most doors on the map are closed to protect vulnerable installations. If a person wants to access these areas, the 
    controller needs to open the door. GPS data is used to simulate people walking around the installations. Since this 
    data is premade it will not react to closed door by stopping, instead people will continue on through closed doors. In 
    a real life scenario the opening and closing of virtual doors will have an effect on the real world doors which in 
    turn will of course influence the behavior of people. Therefore this problem is only present in our simulated case. To 
    open or close a door click on the geometry of the door. A popup will appear with an image of a door the image can be 
    clicked and the door will be changed from closed to open or the other way around. If a door is currently open the 
    image will be one of a closed door while if the door is closed the image will depict an open door (image 3).

![dashboard_2](https://cloud.githubusercontent.com/assets/16044499/12173373/bf0a3a0e-b556-11e5-8863-34ace686ac0b.PNG)      
Image 3: the popup of a currently closed door