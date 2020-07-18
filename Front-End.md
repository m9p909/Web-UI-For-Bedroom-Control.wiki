# Front End

## Raspberry pi Class
The Raspberry Pi Typescript class is intended to be the main interface between the raspberry Pi and the User interface. In future iterations it will use web sockets to create two way interaction, but for this iteration it just calls the REST API I built for the raspberry pi.

This class is very self explanatory. The functions describe exactly what they do. The functions are predominantly called by the server for server side generation. The data that the class delivers changes very slowly so it's not worth having the client constantly get those values again. 

## NextJS pages

![Class Diagram](https://i.ibb.co/BGh7sz9/Class-Diagram1.jpg)

The above diagram shows how I imagined the system would work, only variables and functions used are pictured. The NextJSPages are not officially 'classes' however the way they act is similar in the sense that their functions are tied to their variables and the variables are only available within the scope of the file. Also there are hooks to generate code on build, or on rendering the page. I used a hook to do server side rendering. I initially planned to do far more, but I'm already getting a good grade in this class and can't justify spending more time on it. I hope to have enough time to complete this project in august. 

In terms of UX design criteria, Response time is a primary reason I used React and NextJS. NextJS saves common react objects between pages so you'll notice that when clicking between the blank page and the main page there is barely any response time and the website doesn't refresh. The UI is also very easy to use on any Device thanks to Bootstrap. 

## State Machine of UI
![StateMachine](https://i.ibb.co/dtH5J5S/Screenshot-2020-07-17-20-16-54.png)


