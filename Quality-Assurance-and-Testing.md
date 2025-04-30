# How to run tests  
  
  
## Cypress  
  
To run the Cypress tests, follow the backend documentation project setup here  
  
https://github.com/OtagoPolytechnic/Air-Quality-Monitoring-System/wiki/Backend-Documentation  
  
Until the seed then enter  
  
`npm run seed:cypress`  
  
Follow the rest of the backend documentation setup  
  
Then in the frontend enter  
  
`npx cypress open`  
  
  
## Local  
  
To run the tests, you will need to make sure you are in the frontend folder if you are not then run the command cd frontend. Once in the frontend you will need to run 
  
`npm run test `   
  
to run all the local tests  
  
  
## Jest  
  
## CI pipeline editing   
  
  
    
  
 
# Test Plan  
  
###  Cypress tests   
  
* Login and register tests
* Test the admin panel features
* Error handling tests
* Test the settings and the background colour with it

###  Component tests    
  
* Update Admin Table and Blocks Table tests to test the crud functions when implemented
* Add the User Table test and test the crud functions and rendering
* Test the offline mode for sensors renders
* Test the last 24 hours button
* Test the login and logout features

###  User tests  
  
* Give the application to the user and observe and analyze their behavior to improve application
* Test if the user can go to and see the last week of a specific sensor
  
