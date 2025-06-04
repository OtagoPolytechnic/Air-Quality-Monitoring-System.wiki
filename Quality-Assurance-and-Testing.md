# Test Plan

## Cypress Tests
- Login and register tests  
- Test the admin panel features  
- Error handling tests  
- Test the settings and the background colour with it  

## Component Tests
- Update Admin Table and Blocks Table tests to test the CRUD functions when implemented  
- Add the User Table test and test the CRUD functions and rendering  
- Test the offline mode for sensors renders  
- Test the last 24 hours button  
- Test the login and logout features  

## Selenium Tests
- Test routes  
- Test login and logout  

## Manual Testing
- Perform manual testing to ensure all features function as expected  
- Verify UI elements, data rendering, and interactions  
- Check for any unexpected behavior not covered by automated tests  

## User Tests
- Give the application to the user and observe and analyze their behavior to improve application  
- Test if the user can go to and see the last week of a specific sensor  

  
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
  
  
## Selenium  
  
In order to run the selenium tests change to branch 
selenium-tests the close the IDE.   
  
Go into the repo then the 'frontend' folder  
  
From here click into the 'Air Quality Monitoring Tests' folder, locate the Air-Quality-Monitoring-System-Tests.csproj and open with Visual Studio  
   
![image](https://github.com/user-attachments/assets/9e6112c3-56d1-423d-bcd0-b5b341e71e30)

  
Find the test that you want to run and right click on the Test Method code block as indicated below select 'Run Test' from the menu  
  
![{BE4347E4-4019-45A4-8A78-71831951EF35}](https://github.com/user-attachments/assets/ad6a0565-f8e8-484e-bebd-781d87e49c6e)
  
Once the test has been run, you can see the results in 'Test Explorer'  
  
![image](https://github.com/user-attachments/assets/b9143c99-80cd-4f2b-9a43-21df5a121964)
  
If you don't see 'Test Explorer' it can be opened by going to 'Test' from the menu then clicking 'Test Explorer'
  

   
  
  
    
  
 

  
