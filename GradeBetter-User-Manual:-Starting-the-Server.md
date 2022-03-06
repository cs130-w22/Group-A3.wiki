From here, we want to start the front end of the server on localhost:3000

Prior to doing this, on one terminal window, run the backend so that there is a connection to the frontend part of the server.
To do this, make sure you are in the gradebetter directory*. 
From there, run:
* cd backend 
* ./backend 

_Troubleshooting*_
If this gives any issues, make sure SQLite is installed. To do this, run 
* cd backend 
* ./backend -D -I 

Once that is installed, you can run 
./backend -p 8080

In a new terminal, make sure you are in the gradebetter directory*.
From there, run:
* cd frontend 
* yarn start 

_Troubleshooting*_
If this gives any issues, try redownloading yarn in this directory. 

The server should open up in a new tab and look like this:
<img width="1347" alt="Screen Shot 2022-03-05 at 5 09 30 PM" src="https://user-images.githubusercontent.com/97317632/156904932-35d6cb3f-b78d-4be0-a7ee-d89a5dd2b0b5.png">

