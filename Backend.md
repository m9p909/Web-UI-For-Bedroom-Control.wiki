# Backend

The backend is very simple, it's a flask server that returns data in the form of json objects. The main class is Sensors, which asynchronously updates it's data every second and can accept requests for the data. The main script starts the flask server and gives it the functions from the Sensors class. The core structure of sensors will remain the same, but much of it will be rewritten to get data directly from raspberry pi sensors or arduino sensors. 

![](https://i.ibb.co/rpxZ9w2/Rasp-PIWebserver-Sequence-Diagram.png)
