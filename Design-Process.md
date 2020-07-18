# Design Process

Since, I will most likely be the only user of this app, and the only client. The main goals of the app revolve around what I want. Initially I just wanted to be able to see how hot it is in my room on my phone, but then I started getting creative and developed a long list of goals. When I started I had a lot of requirements, however I've had to slim the requirements down significantly for v1 as  I realized how hard this project actually is.  


### Features(this was mostly brainstorming, hopefully most of these will eventually be implemented)
- modify RoomMate notification system (Add remove or rearrange members)
- get temperature of bedroom (arduino temp sensor)
- Humidity of bedroom
- Is computer on?
- Is computer booted to windows or linux? (useful to know if I can use Teamviewer to access my computer)
- button that has the rasp pi play a motivational quote
- history of people that walked in or out the door and their height (arduino ultrasonic sensor tests the height of everyone that walks in)
- play spotify on rasp pi
- Fan on or off switch
- Light switch
- jazz button, dims the lights and plays jazz (Chill button)
- party button, makes rainbow lights and plays electro music
- maybe other mood buttons, sad, angry, happy etc. 
- somehow integrating https://mycroft.ai/, this one is a little iffy
- light content in room(photoresistor, or something else depending on whats available)
- test if door is open
- panic button, available in the menu that does the same thing as the chill button

list of tabs:
- Main(displays temp, humidity, light content, is my room empty, is door open) 
- mood page (list of moods and buttons that change the mood), 
- settings(door history such as people that walked in or out the door, reset button, disable/enable tracking(for privacy), )
- Computer info (shows info about my desktop)
- Control Panel (lights on/off, fan on/off, computer on/off)
- Motivational quote page

### UI Requirements v1 (for SEG2105 Final)
- front page lists the temperature, humidity, light content, is door open
- responsive navbar
- another tab to show that the navbar works
- gets data from another server
- full build and testing scripts
- Sensors should be offline, (no port to internet) for privacy, a mic might be added in the near future to sense if room is empty

list of tabs:
- Main(displays temp, humidity, light content, is my room empty, is door open) 

### Initial list of requirements:
- front page lists the temperature, humidity, light content, is door open
- motivational quote button should also display a quote in case I'm not in my room
- is computer on indicator
- windows or linux indicator
- fan on or off switch
- page with mood buttons
- Light switch
- Simulation for all these elements, maybe prints to web console

In the initial list, I'd planned to just write Typescript to simulate all these functions however I realized it would be more interesting  to make a comprehensive demo of a very small part of the system instead of a weak demo of a lot of pieces of the system. 

### Architecture 
The project followed a layered architecture in my design plan, it looks very similar to my sequence diagram in the Backend section. Between each layer, there were initially dummy functions that returned static or random values to take the place of the actual values. In this case the values that are random are the values that would normally be read by the sensor. 

![](https://i.ibb.co/mBrT2k7/layered-Architecture.png)

It also followed a client-server architecture, since there was a client and a server. There is also a broker pattern, where the NodeJS server acts as the client and the flask server is the broker, and the sensor is the remote object.

These patterns were Identified and planned out in advance. 


