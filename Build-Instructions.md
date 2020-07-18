# Web-UI-For-Bedroom-Control
This app will eventually be the main user interface for my raspberry pi bedroom control and monitoring system. 


install and run instructions:
1. Install flask
2. run main.py
3. npm install in the my-app folder
4. npm run start or npm run dev

It's very important to start the python module first then the nextJS module. The nextJS module doesn't have proper error handling yet so i could fail without error if the python module isn't up.

Python Module: will need to install flask using 'pip install flask'. Then just run the main.py and the raspberry pi server is up and running. There is a venv in the repo, however it most likely won't work with your computer. You might need to delete this folder and make a new venv. 

NodeJS/nextJS module: The command to install the folder is 'npm install'. Next you can run the dev server by typing 'npm run dev' or start the build server by typing 'npm run start'
